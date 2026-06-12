# Research: sources/linux/arch/arm64/kernel/entry-fpsimd.S

## Purpose
This file contains the low-level assembly save/restore primitives for arm64 floating-point and vector state: classic FPSIMD, SVE vector state, and SME ZA/ZT state.

## Important APIs and Data Structures
- `fpsimd_save_state` / `fpsimd_load_state`: save and restore the base FP/SIMD register set from a `struct fpsimd_state` buffer.
- `sve_save_state` / `sve_load_state`: save and restore SVE state plus FPSR and optional FFR.
- `sve_get_vl`, `sve_set_vq`, `sve_flush_live`: query or program SVE vector length and clear live non-FPSIMD SVE state.
- `sme_get_vl`, `sme_set_vq`, `sme_save_state`, `sme_load_state`: SME vector-length and ZA/ZT save/restore helpers.
- Most of the real register-loop logic comes from macros in `asm/fpsimdmacros.h`.

## Control Flow
Each symbol is a thin wrapper around arch macros. The FPSIMD helpers save or restore the fixed 32 128-bit vector registers and status/control state. When `CONFIG_ARM64_SVE` is enabled, the SVE helpers save or restore the scalable vector register payload, predicate registers, FPSR, and optionally FFR; `sve_flush_live` zeros all scalable parts beyond the FPSIMD-compatible low 128 bits and optionally FFR. When `CONFIG_ARM64_SME` is enabled, the SME helpers query the streaming vector length, save/load the ZA matrix state, and optionally spill/load ZT registers.

## Dependencies
- Macro implementations in `asm/fpsimdmacros.h`.
- Build-time feature guards `CONFIG_ARM64_SVE` and `CONFIG_ARM64_SME`.
- Called from higher-level FPSIMD/SVE/SME management code and syscall/exception paths in `entry-common.c`.

## Integration Points
- `entry-common.c` relies on these primitives indirectly through FPSIMD subsystem helpers when entering/exiting syscalls and exceptions.
- `cpufeature.c` SVE/SME vector-length probing and verification depend on the underlying architectural support that these routines manipulate.
- Context switch and signal/frame code elsewhere in arm64 use these primitives to materialize architectural register state.

## Risks
- These are architecture-state serialization primitives; any offset or macro mistake corrupts task state silently.
- `sve_flush_live` assumes the caller already set the desired VQ. Using it with mismatched live hardware state would clear the wrong register footprint.
- SME save/load code leaves `x0` advanced past the ZA payload, so callers must respect that calling convention.

## Test/Build Signals
- Almost entirely config-gated: SVE and SME symbols only exist when enabled.
- No initcalls or logging; failures show up indirectly as corrupted FP/vector state, bad signal frames, or task-state mismatch across syscalls and context switches.
- Build success against the macro layer is important because these wrappers are very thin and expose macro contract breakage immediately.
