
```C#
int[] numbers = { 1, 2 };

// XOR Swap
for (int i = 0; i < iterations; ++i) {
    numbers[0] ^= numbers[1];
    numbers[1] ^= numbers[0];
    numbers[0] ^= numbers[1];
}

// Temporary Variable Swap
timer.Start();
for (int i = 0; i < iterations; ++i) {
    //int tmp = numbers[0];
    //numbers[0] = numbers[1];
    //numbers[1] = tmp;
    int tmp = numbers[0];
    numbers[0] = numbers[1];
    numbers[1] = numbers[0];
}
```


Temporary Variable 을 이용하여 Swap하는 것이 더 빠르다.