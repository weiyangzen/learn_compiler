# Research: sources/linux/drivers/misc/lkdtm/fortify.c

## Purpose
This LKDTM category tests runtime detection from fortified string and memory helpers. The tests deliberately bypass compile-time object-size checks using dynamic or volatile sizes, then perform writes that should be trapped by `CONFIG_FORTIFY_SOURCE`.

## Important APIs/Data Structures
The file registers `FORTIFY_STR_MEMBER`, `FORTIFY_MEM_OBJECT`, `FORTIFY_MEM_MEMBER`, and `FORTIFY_STRSCPY` through a `crashtype` array. It uses `strscpy()`, `memcpy()`, `strlen()`, `strcmp()`, `strncmp()`, `kmalloc()`, and `kstrdup()`. `fortify_scratch_space` prevents the compiler from optimizing away test effects.

## Control Flow
Each test prepares a small object or member, creates a size that is not a compile-time constant, performs a legitimate setup operation, then attempts an overflow. If the system survives the overflow, the test logs `FAIL` and calls `pr_expected_config(CONFIG_FORTIFY_SOURCE)`. `FORTIFY_STRSCPY` also verifies normal `strscpy()` return values before the final overflow attempt.

## Dependencies
It depends on LKDTM core category registration, slab allocation, kernel string helpers, and compiler/kernel fortify instrumentation.

## Integration Points
`fortify_crashtypes` is included by `core.c` in the global category list. The tests are selected through the LKDTM debugfs interface or module crashpoint parameters.

## Risks
The whole purpose is unsafe writes, so a disabled or ineffective fortify configuration can allow object/member corruption. Some calls are shaped to avoid compile-time errors, making runtime behavior sensitive to compiler optimization and object-size analysis.

## Test/Build Signals
Expected protected behavior is a fortify warning or crash before the `FAIL` log. If built without `CONFIG_FORTIFY_SOURCE`, the expected-config helper explains that survival may be expected.
