# Research: sources/linux/tools/perf/util/include/asm/cpufeature.h

## Purpose
This compatibility header lets perf include x86 kernel assembly sources, specifically `arch/x86/lib/memcpy_64.S`, without pulling in the full kernel CPU feature framework.

## Important APIs/Data Structures
The file defines an include guard and one dummy feature macro: `X86_FEATURE_REP_GOOD` as `0`.

## Control Flow
There is no runtime control flow. Preprocessor flow is limited to the include guard and the constant definition.

## Dependencies
The header has no includes. It implicitly depends on imported assembly expecting the symbol `X86_FEATURE_REP_GOOD` to exist.

## Integration Points
The integration point is perf's user-space build of kernel-derived x86 memory routines. This header satisfies a narrow compile-time dependency while avoiding kernel feature detection infrastructure.

## Risks
The value is a dummy placeholder, so this file must not be treated as a real CPU feature API. If imported code starts depending on additional feature macros or true feature values, this shim must be updated deliberately.

## Test/Build Signals
Build success of perf objects that include `arch/x86/lib/memcpy_64.S` is the primary signal. There is no meaningful runtime test for this stub.
