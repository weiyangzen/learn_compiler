# Research: sources/linux/tools/testing/selftests/arm64/fp/zt-ptrace.c

## Purpose
Ptrace ABI test for SME2 ZT0 state and its interaction with ZA enablement.

## Important APIs/Data Structures
Uses `NT_ARM_ZA`, `NT_ARM_ZT`, `ZT_SIG_REG_BYTES`, `struct user_za_header`, and helpers `get_za()`, `set_za()`, `get_zt()`, and `set_zt()`. Global `sme_vl` stores a valid SME vector length used when toggling ZA.

## Control Flow
`main()` skips unless SME2 is available and reads the current SME VL. The child stops under ptrace. The parent attaches and runs three cases: reading ZT with ZA disabled should return zeros, writing then reading ZT should round-trip data, and writing ZT should enable ZA while leaving ZA data zeroed.

## Dependencies
Depends on ptrace regsets for ZA and ZT, SME2 HWCAP2, `prctl(PR_SME_GET_VL)`, `asm/sigcontext.h`, `asm/ptrace.h`, and kselftest.

## Integration Points
Complements `fp-ptrace.c` ZT coverage with focused semantics around ZA disabled/enabled state.

## Risks
The `ptrace_enable_za_via_zt()` check labels any non-zero ZA byte as failure while its comment says register data should be non-zero; this looks semantically suspicious and should be reviewed before behavioral edits. ZT is fixed-size while ZA is VL-dependent, so mixed checks need careful sizing.

## Test/Build Signals
Sets a three-test plan after SME2 detection. A pass reports all three ZT/ZA interaction cases and prints kselftest counts.
