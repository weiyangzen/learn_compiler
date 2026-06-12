# Research: sources/llvm-project/libunwind/src/shadow_stack_unwind.h

## Purpose

`shadow_stack_unwind.h` abstracts shadow-stack popping for libunwind resume paths. It supports Intel CET shadow stacks on ELF x86 and AArch64 Guarded Control Stack when enabled by compiler and hardware feature macros.

## Important APIs and Data Structures

The key macro is `_LIBUNWIND_POP_SHSTK_SSP(x)`, defined for CET or GCS builds to advance/pop `x` shadow-stack entries. It also declares `__libunwind_shstk_get_registers(unw_cursor_t *)` and `__libunwind_shstk_get_jump_target(void)`, helper entry points used by shadow-stack-aware unwind code.

## Control Flow

For CET, the macro reads `_get_ssp()`, skips work when the shadow-stack pointer is zero, then repeatedly calls `_inc_ssp` in chunks no larger than 255 entries. For AArch64 GCS, it calls `__chkfeat(_CHKFEAT_GCS)` before issuing `__gcspopm()` per entry, because the binary may contain GCS instructions while the runtime feature is disabled.

## Dependencies

The header includes `libunwind.h`. CET support depends on `__CET__`, `__SHSTK__`, `<cet.h>`, and `<immintrin.h>`. GCS support depends on `_LIBUNWIND_TARGET_AARCH64`, `__ARM_FEATURE_GCS_DEFAULT`, `<arm_acle.h>`, `_CHKFEAT_GCS`, `__chkfeat`, and `__gcspopm`.

## Integration Points

Resume and register-restore paths include this abstraction when they need to keep hardware shadow stacks consistent with architectural control transfer. It is related to AArch64 assembly feature notes in `assembly.h` and AArch64 restore logic in `UnwindRegistersRestore.S`.

## Risks

Popping the wrong count desynchronizes the architectural and shadow stacks. Issuing GCS instructions without runtime support can fault, hence the feature check. CET chunking must respect intrinsic limits. Unsupported platforms intentionally receive no macro definition, so callers must be feature-gated.

## Test and Build Signals

Build signals include CET-enabled x86 ELF and GCS-enabled AArch64 configurations. Runtime signals come from resume/unwind tests under shadow-stack-enabled toolchains and any platform CI that exercises exception unwinding with CET or GCS active.
