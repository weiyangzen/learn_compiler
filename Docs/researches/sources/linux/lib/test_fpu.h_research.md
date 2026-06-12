# Research: sources/linux/lib/test_fpu.h

## Purpose
- Declares the architecture-independent entry point for the kernel FPU selftest implementation.

## Important APIs/Data Structures
- `int test_fpu(void);` is the only exported declaration in the header.
- The include guard `_LIB_TEST_FPU_H` prevents duplicate declarations across the glue and implementation units.

## Control Flow
- The header has no runtime control flow.
- `test_fpu_glue.c` includes it before calling `test_fpu()` inside a protected kernel FPU section.

## Dependencies
- No external headers are required beyond the include guard and prototype.
- The implementation must provide a matching `int test_fpu(void)` symbol.

## Integration Points
- Connects the debugfs-facing glue module to the floating-point arithmetic implementation.
- Keeps the FPU test split so code needing kernel FPU begin/end handling is separate from the arithmetic checks.

## Risks
- Changing the prototype requires coordinated updates to both `test_fpu_glue.c` and `test_fpu_impl.c`.
- The header does not encode the requirement that callers wrap the implementation with `kernel_fpu_begin()` and `kernel_fpu_end()`.

## Test/Build Signals
- Build signal is successful compilation of both FPU test translation units with a matching prototype.
- Runtime behavior is provided by the glue and implementation files, not by this header directly.
