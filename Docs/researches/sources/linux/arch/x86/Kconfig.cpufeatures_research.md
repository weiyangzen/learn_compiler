# Research: sources/linux/arch/x86/Kconfig.cpufeatures

## Purpose
This file maps x86 configuration choices onto compile-time required and disabled CPU feature bits. Its output is not executable code directly; it feeds generation of `asm/cpufeaturemasks.h`, letting low-level x86 code treat feature predicates as compile-time constants.

## Important APIs/Data Structures
- Symbols follow a strict naming convention such as `X86_REQUIRED_FEATURE_CX8` and `X86_DISABLED_FEATURE_IBT`.
- The comments document the contract with `arch/x86/include/asm/cpufeatures.h` and the AWK generation step that turns these Kconfig results into bitmasks.
- Required features cover assumptions like `NOPL`, `CMOV`, `PAE`, `MSR`, `LM`, and `UP`.
- Disabled features mask out facilities not compiled in, such as `PKU`, `PTI`, `RETPOLINE`, `LAM`, `SGX`, `TDX_GUEST`, `USER_SHSTK`, `IBT`, `FRED`, and `SEV_SNP`.

## Control Flow
- The file begins with explanatory comments describing how Kconfig symbols correspond to cpufeature bits and generated masks.
- It then declares required-feature symbols with `def_bool y` plus dependency clauses.
- The latter half declares disabled-feature symbols that become true when a corresponding capability is absent from the current configuration.

## Dependencies
- Dependencies reference many symbols defined in `Kconfig` and `Kconfig.cpu`, including `X86_64`, `X86_CX8`, `X86_CMOV`, `SMP`, mitigation symbols, memory-protection features, and guest/virtualization support.
- The top-level x86 Kconfig sources this file near the end.

## Integration Points
- `arch/x86/Makefile` generates the cpufeature mask header from this symbol set.
- Low-level C and assembly code that tests `X86_FEATURE_*` effectively consumes the masks produced from this file.
- Mitigation-sensitive code and boot-time feature validation depend on these masks accurately reflecting the configured kernel.

## Risks
- The file is extremely sensitive to naming. A mismatch between `X86_FEATURE_*` and the Kconfig symbol names breaks generation rather than producing an obvious syntax error here.
- An incorrect `depends on` can produce a kernel that assumes hardware support it does not really require or masks out support that code expects to use.
- Because the final consumer is generated data, regressions may be hard to trace back to this file without inspecting the generated header.

## Test/Build Signals
- Successful generation of `arch/x86/include/generated/asm/cpufeaturemasks.h` is the primary build signal.
- Builds with contrasting configs, such as `X86_64` versus `X86_32` or mitigations on versus off, should produce corresponding bitmask changes.
- Runtime feature-validation code and mitigation behavior are downstream signals when these masks change.
