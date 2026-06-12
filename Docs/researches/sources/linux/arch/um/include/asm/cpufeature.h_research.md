# Research: sources/linux/arch/um/include/asm/cpufeature.h

## Purpose
- Adapts x86 CPU feature testing and static alternative patching machinery for UML so the architecture can reuse x86 capability semantics.

## Important APIs/Data Structures
- Primary callable surface includes `_static_cpu_has`, `setup_clear_cpu_cap`, `goto`.
- Important constants/macros include `_ASM_UM_CPUFEATURE_H`, `X86_CAP_FMT`, `x86_cap_flag`, `test_cpu_cap`, `CHECK_BIT_IN_MASK_WORD`, `cpu_has`, `this_cpu_has`, `cpu_feature_enabled`, `boot_cpu_has`, `set_cpu_cap`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Call sites most often enter through helpers such as `_static_cpu_has`, with all execution happening in the including compilation unit.
- Preprocessor inclusion of `asm/processor.h`, `asm/asm.h`, `linux/bitops.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `asm/processor.h`, `asm/asm.h`, `linux/bitops.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Most dependencies are architecture glue points: generic asm headers provide defaults, and this file narrows them for UML where needed.

## Integration Points
- Integration happens implicitly whenever generic kernel code includes the UML asm directory and picks up these overrides instead of another architecture's behavior.

## Risks
- The biggest risk is interface drift: because this file is small or declarative, consumers may depend on details that are not enforced anywhere except successful compilation.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
