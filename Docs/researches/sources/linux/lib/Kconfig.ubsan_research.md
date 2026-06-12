# Research: sources/linux/lib/Kconfig.ubsan

## Purpose
`Kconfig.ubsan` defines Undefined Behavior Sanitizer configuration for runtime detection of selected C undefined-behavior classes through compiler instrumentation.

## Important APIs/Data Structures
- `ARCH_HAS_UBSAN` gates architecture support.
- `menuconfig UBSAN` enables the sanitizer.
- `UBSAN_TRAP` trades verbose runtime handlers for trap instructions.
- Compiler probes include `CC_HAS_UBSAN_BOUNDS_STRICT` and `CC_HAS_UBSAN_ARRAY_BOUNDS`.
- Bounds symbols include `UBSAN_BOUNDS`, `UBSAN_BOUNDS_STRICT`, `UBSAN_ARRAY_BOUNDS`, and `UBSAN_LOCAL_BOUNDS`.
- Other checks include `UBSAN_SHIFT`, `UBSAN_DIV_ZERO`, `UBSAN_UNREACHABLE`, `UBSAN_INTEGER_WRAP`, `UBSAN_BOOL`, `UBSAN_ENUM`, `UBSAN_ALIGNMENT`, and `UBSAN_KVM_EL2`.
- `TEST_UBSAN` builds a module that triggers undefined behavior for testing.

## Control Flow
Kconfig exposes UBSAN when the architecture advertises support. Inside the `if UBSAN` block, compiler feature probes select the exact sanitizer flags available. Several checks default on with `UBSAN`, while others require explicit compiler support or are disabled behind `BROKEN`, `COMPILE_TEST`, or architecture constraints. Trap mode changes which checks are legal and how violations are reported.

## Dependencies
- Depends on `ARCH_HAS_UBSAN`.
- Individual checks depend on compiler options such as `-fsanitize=bounds-strict`, `array-bounds`, `shift`, `integer-divide-by-zero`, `unreachable`, `bool`, `enum`, and `alignment`.
- `UBSAN_DIV_ZERO` excludes Clang due to referenced compiler issues.
- `UBSAN_UNREACHABLE` avoids objtool/unwinder validation conflicts.
- `TEST_UBSAN` depends on module builds via `depends on m`.
- `UBSAN_KVM_EL2` depends on `ARM64`.

## Integration Points
- Sourced by `Kconfig.debug` under Generic Kernel Debugging Instruments.
- Drives sanitizer compiler flags and runtime handler inclusion through the kernel build system.
- `TEST_UBSAN` connects to the lib Makefile's `test_ubsan.o` entry and sanitizer-specific build flags.
- `UBSAN_KVM_EL2` extends sanitizer coverage into ARM64 KVM EL2 code paths.

## Risks
- Trap mode reduces code size but makes reports less informative and can turn warnings into destabilizing exceptions.
- Alignment checking can generate false positives on architectures with efficient unaligned access, so it defaults based on architecture capability and excludes trap/compile-test contexts.
- Integer wrap checking is experimental and gated by `BROKEN`.
- Compiler-specific differences between GCC and Clang must stay reflected in the feature probes and derived symbols.

## Test/Build Signals
- Build signal: selected UBSAN checks correspond to accepted compiler flags and `ubsan.o` builds with sanitizer instrumentation disabled for itself.
- Runtime signal: intentional undefined behavior triggers either verbose UBSAN reports or traps, depending on `UBSAN_TRAP`.
- Test signal: `TEST_UBSAN=m` builds and can be loaded to exercise detection paths.

