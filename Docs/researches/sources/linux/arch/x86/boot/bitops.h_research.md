# Research: sources/linux/arch/x86/boot/bitops.h

## Purpose
This header provides minimal bit-test and bit-set helpers for the x86 real-mode boot code, avoiding dependence on the kernel’s full bitops implementation.

## Important APIs/Data Structures
- Inline helpers: `constant_test_bit()`, `variable_test_bit()`, and `set_bit()`.
- Macro API: `test_bit(nr, addr)` selects between constant-foldable and runtime assembly implementations.
- The functions operate on `u32`-based bit arrays.

## Control Flow
- `test_bit` uses `__builtin_constant_p` to choose a pure C path for compile-time constant bit numbers.
- Runtime bit tests use `btl` and capture the carry flag as a boolean.
- `set_bit` uses `btsl` directly against memory.

## Dependencies
- Depends on `<linux/types.h>` and `<asm/asm.h>`.
- The header intentionally defines `_LINUX_BITOPS_H` to suppress inclusion of the normal kernel bitops header in this environment.

## Integration Points
- `boot.h` includes this header, making the helpers available across the setup code.
- The compressed cpuflags wrapper indirectly relies on `test_bit` behavior when checking boot-time CPU flags.

## Risks
- The implementation is intentionally narrow and only suitable for the boot environment; using it as a drop-in replacement for full kernel bitops would be incorrect.
- Memory alignment and operand-size assumptions are minimal but still architecture-specific.

## Test/Build Signals
- The build signal is simple inclusion and inlining into setup objects.
- Runtime signal comes indirectly from callers like CPU flag checks behaving correctly in early boot.
