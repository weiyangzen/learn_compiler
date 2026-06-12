# Research: sources/linux/arch/x86/Kconfig.cpu

## Purpose
This file specializes x86 CPU-selection policy. It exposes processor-family choices for 32-bit builds, enables optional native tuning for 64-bit builds, derives implied cacheline and instruction capability symbols from the selected CPU, and controls which vendor-specific support code is compiled in.

## Important APIs/Data Structures
- The opening `choice` enumerates 32-bit processor families such as `M586`, `M686`, `MPENTIUM4`, `MK7`, `MGEODE_LX`, `MATOM`, and others.
- `CC_HAS_MARCH_NATIVE` and `X86_NATIVE_CPU` govern whether the build can safely emit `-march=native`.
- Derived capability symbols such as `X86_TSC`, `X86_CX8`, `X86_CMOV`, `X86_HAVE_PAE`, `X86_L1_CACHE_SHIFT`, and `X86_MINIMUM_CPU_FAMILY` convert CPU selection into machine-readable traits.
- `PROCESSOR_SELECT` and vendor toggles like `CPU_SUP_INTEL`, `CPU_SUP_AMD`, `CPU_SUP_HYGON`, `CPU_SUP_CENTAUR`, and `CPU_SUP_ZHAOXIN` control vendor-specific support objects.

## Control Flow
- On 32-bit builds, the file starts with a CPU-family choice that drives help text, optimization intent, and later implied symbols.
- It then defines a small number of compiler-capability symbols for native tuning and generic x86 policy.
- The second half computes architecture traits from the selected CPU family and exposes a vendor-support menu so the final kernel only includes the needed detection and quirk code.

## Dependencies
- Most early CPU-family options depend on `X86_32`.
- Native tuning depends on `X86_64` plus compiler support checks.
- Many derived symbols depend on the family choice, and some vendor toggles depend on `PROCESSOR_SELECT`, `EXPERT`, or `!64BIT`.

## Integration Points
- `arch/x86/Makefile` consumes the family and native-tuning symbols to set `-march`, `-mtune`, cacheline assumptions, and related flags.
- `Kconfig.cpufeatures` builds on symbols such as `X86_CX8` and `X86_CMOV` to define required feature masks.
- Vendor support toggles directly affect which CPU-specific detection, microcode, errata, and tuning paths are built elsewhere in x86.

## Risks
- The file encodes policy rather than runtime detection, so a wrong CPU-family choice can make the resulting kernel fail on older hardware.
- Derived feature symbols are easy to underestimate: a single dependency mistake can misstate compile-time assumptions and break low-level code generation.
- Native tuning is inherently host-specific and can reduce portability if enabled unintentionally.

## Test/Build Signals
- Different `.config` selections should visibly change compiler flags and the generated cpufeature mask header.
- Successful builds for both `X86_32` and `X86_64` paths are important because the file has separate control flows for each.
- Boot success on representative vendor families is the real runtime signal, especially when family-specific implied symbols are changed.
