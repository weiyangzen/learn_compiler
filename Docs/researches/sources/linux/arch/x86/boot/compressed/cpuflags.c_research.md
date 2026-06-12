# Research: sources/linux/arch/x86/boot/compressed/cpuflags.c

## Purpose
This file adds a compressed-boot wrapper around the shared early CPU flag collection code and exposes a single convenience predicate for feature checks in the decompressor.

## Important APIs/Data Structures
- It includes `../cpuflags.c` to reuse the shared flag-gathering implementation.
- Exported function: `bool has_cpuflag(int flag)`.
- Relies on shared global state `cpu.flags` filled by `get_cpuflags()`.

## Control Flow
- `has_cpuflag()` simply calls `get_cpuflags()` to ensure the shared CPU flag structure is populated, then returns `test_bit(flag, cpu.flags)`.

## Dependencies
- Depends entirely on the shared `../cpuflags.c` implementation and its expected globals/macros.
- Also depends on the availability of the boot-time bitops helpers used by `test_bit`.

## Integration Points
- Compressed boot code can query CPU capabilities without duplicating flag-collection logic.
- The object is always linked into the decompressor image via `vmlinux-objs-y`.

## Risks
- The wrapper is tiny, so its risk is mostly hidden coupling to the included shared implementation.
- If the included file’s initialization assumptions change, `has_cpuflag()` may stop being sufficient on its own.

## Test/Build Signals
- Build signal is successful inclusion of the shared file and the presence of `has_cpuflag()` in the decompressor.
- Runtime signals come from any decompressor paths that gate behavior on CPU feature bits.
