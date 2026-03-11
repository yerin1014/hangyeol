# hangyeol

## 프로그래밍기능사

### C언어
  - 삼항연산자
```

#include <stdio.h>

int main() {
    int a = 1;
    printf("%d", a > 5 ? 5 : 3); // (조건식) ? 참 : 거짓
    return 0;
}


```

```
#include <stdio.h>

int main() {
    int cnt = 0, i = 1;

    for(i = 1 ; i < 100; i *= (i + 1)) {
        // i가 100보다 크면 i*(i+1)을 함. 
        // 1*2 = 2, 2*3 = 6, 6*7= 42, 42*43 = 1806
        cnt++;
        // 한 번 끝날 때마다 하나씩 더해서 4가 나옴.
    }

    printf("%d\n", i+cnt);
    printf("%d\n", i);
    printf("%d", cnt);
    return 0;
}
'''
