# Research: sources/linux/tools/testing/selftests/arm64/fp/fp-ptrace-asm.S

## Purpose
Assembly partner for `fp-ptrace.c`. It loads caller-provided FPSIMD, SVE, SME ZA/ZT, SVCR, and FPMR state into architectural registers, stops at `brk #0` so the parent can mutate ptrace regsets, then saves the resulting architectural state back to global buffers for comparison.

## Important APIs/Data Structures
The only exported symbol is `load_and_save(int flags)`. The `flags` argument uses `HAVE_*` bits from `fp-ptrace.h`; SVCR state uses `SVCR_SM` and `SVCR_ZA`. The routine reads and writes global buffers declared in `fp-ptrace.c`: `v_*`, `z_*`, `p_*`, `ffr_*`, `za_*`, `zt_*`, `fpmr_*`, `sve_vl_out`, `sme_vl_out`, and `svcr_*`. SME helper macros and `REG_FPMR` come from `sme-inst.h`.

## Control Flow
`load_and_save` first loads FPSIMD V registers. If SME is enabled in the feature flags, it programs SVCR, optionally loads ZA rows and ZT0, and handles streaming-mode SVE state. If SVE is available, it loads Z registers, predicate registers, and FFR where architecturally valid. FPMR is loaded last because it depends on the current mode. The first breakpoint lets the parent inspect and write regsets. The routine then stores FPSIMD/FPMR/SME/SVE state into output buffers, reaches a second breakpoint for the parent to read memory state, clears SME mode, and returns.

## Dependencies
Depends on AArch64 SVE assembly support, raw SME/FPMR system register encodings from `sme-inst.h`, and shared C globals from `fp-ptrace.c`. It assumes the kernel delivers ptrace-visible breakpoints for `brk #0` and that the test binary links this object with the C driver.

## Integration Points
`fp-ptrace.c` initializes input and expected buffers, forks a tracee, and calls this symbol from the child. Parent-side ptrace checks are synchronized with the two breakpoints emitted here.

## Risks
The file is tightly coupled to buffer sizes and feature-bit meanings in `fp-ptrace.c` and `fp-ptrace.h`. Missing feature guards can execute unsupported SVE/SME/FPMR instructions. The final stack restore appears unusual (`ldp ... [sp, #-0x10]`) and is worth preserving only if confirmed by the existing test behavior.

## Test/Build Signals
Build requires an arm64 assembler accepting `.arch_extension sve` and the encoded SME instructions. Runtime pass/fail is reported by `fp-ptrace.c`; this assembly has no standalone kselftest output.
