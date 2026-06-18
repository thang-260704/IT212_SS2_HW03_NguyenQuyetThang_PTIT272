# IT212_Ss2_Ls3 - Đọc hiểu & Dò lỗi qua Prompt

// Giải thích nguyên lý sinh lỗi ảo giác AI

Trong bài này, lỗi ảo giác AI xảy ra vì prompt đã đưa vào một thông tin sai ngay từ đầu, đó là phương thức `StringUtils.hasSpecialCharacters()`. Khi người dùng viết prompt theo kiểu khẳng định rằng phương thức này tồn tại, AI có thể bị “mớm mồi” và tiếp tục sinh code dựa trên giả định sai đó.

Theo em, đây là một ví dụ khá rõ của hallucination trong lập trình. AI có thể viết code nhìn rất hợp lý, đúng cú pháp về mặt hình thức, nhưng lại gọi đến một phương thức không tồn tại trong thư viện thật. Nếu lập trình viên không kiểm chứng lại bằng tài liệu chính thức hoặc IDE, đoạn code này sẽ gây lỗi biên dịch.

Vì vậy, khi dùng AI để viết code, nhất là khi liên quan đến thư viện ngoài, người học không nên ép AI dùng một phương thức chưa được kiểm chứng. Thay vào đó, prompt cần yêu cầu AI dùng API chính thức, giải thích cơ sở lựa chọn và tránh tự bịa tên hàm.

// Prompt tối ưu mới do em thiết kế

```text
Bạn là một Java Developer có kinh nghiệm và đang hỗ trợ kiểm tra tính hợp lệ của chuỗi đầu vào.

Hãy viết một hàm Java kiểm tra xem một chuỗi có chứa ký tự đặc biệt hay không.

Yêu cầu:
1. Không được sử dụng các phương thức không chắc chắn tồn tại như StringUtils.hasSpecialCharacters().
2. Chỉ sử dụng API chính thức của Java hoặc thư viện phổ biến đã được kiểm chứng.
3. Nếu dùng Java chuẩn, hãy ưu tiên sử dụng Pattern và Matcher trong package java.util.regex.
4. Hàm cần xử lý được trường hợp chuỗi null hoặc chuỗi rỗng.
5. Sau khi viết code, hãy giải thích vì sao API được sử dụng là có thật và thuộc thư viện chuẩn Java.
6. Trả về code Java hoàn chỉnh, dễ hiểu, phù hợp cho sinh viên đang học Java.
```

// Phản hồi từ AI

```text
Có thể giải quyết bài toán kiểm tra ký tự đặc biệt bằng thư viện chuẩn Java thay vì sử dụng một phương thức không tồn tại trong Apache Commons Lang.

Trong Java, package java.util.regex là API chính thức dùng để làm việc với biểu thức chính quy. Hai class thường dùng là Pattern và Matcher. Pattern dùng để biên dịch biểu thức chính quy, còn Matcher dùng để kiểm tra chuỗi có khớp với mẫu hay không.

Với bài toán này, có thể coi ký tự đặc biệt là các ký tự không phải chữ cái và không phải chữ số. Biểu thức chính quy [^a-zA-Z0-9] sẽ tìm các ký tự nằm ngoài nhóm chữ cái và chữ số.

Code dưới đây xử lý cả trường hợp input null hoặc rỗng.
```

// Đoạn mã nguồn Java do AI sinh ra

```java
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class SpecialCharacterChecker {

    public static boolean hasSpecialCharacters(String input) {

        if (input == null || input.isEmpty()) {
            return false;
        }

        Pattern pattern = Pattern.compile("[^a-zA-Z0-9]");
        Matcher matcher = pattern.matcher(input);

        return matcher.find();
    }

    public static void main(String[] args) {

        System.out.println(hasSpecialCharacters("Hello123"));
        System.out.println(hasSpecialCharacters("Hello@123"));
        System.out.println(hasSpecialCharacters(""));
        System.out.println(hasSpecialCharacters(null));
    }
}
```

// Nhận xét cá nhân

Qua bài này, em hiểu rằng khi dùng AI để viết code, mình không nên đưa vào prompt những tên hàm hoặc thư viện chưa chắc chắn tồn tại. Nếu prompt có thông tin sai, AI có thể sinh ra code sai nhưng nhìn vẫn rất thuyết phục. Vì vậy, lập trình viên cần giữ vai trò kiểm chứng, sử dụng tài liệu chính thức hoặc IDE để đảm bảo code AI sinh ra thực sự chạy được.