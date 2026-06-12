# Research: sources/linux/arch/riscv/kvm/vcpu_config.c

## Purpose
Manages VCPU-level configuration CSR policy such as delegation masks, environment configuration bits, and state-enablement fields derived from the guest ISA and debug mode.

## Important APIs/Data Structures
- Default masks: `KVM_HEDELEG_DEFAULT` and `KVM_HIDELEG_DEFAULT`.
- `kvm_riscv_vcpu_config_init()`: seeds default delegation state.
- `kvm_riscv_vcpu_config_guest_debug()`: toggles breakpoint delegation.
- `kvm_riscv_vcpu_config_ran_once()`: computes `henvcfg` and `hstateen0` from the finalized ISA bitmap.
- `kvm_riscv_vcpu_config_load()`: writes config CSRs either directly or through NaCl shared memory.

## Control Flow
- Early init gives every VCPU a baseline exception/interrupt delegation policy.
- After the VCPU is about to run for the first time, `ran_once()` inspects guest ISA extensions and enables PBMTE, STCE, cache-block operations, ADUE, and relevant Smstateen bits.
- Load writes the computed config into hardware every time CSR restore is needed.

## Dependencies
- Uses guest ISA bitmap checks and optional NaCl CSR synchronization.
- Called from `vcpu.c`.

## Integration Points
- Shapes how later guest CSR accesses and exception routing behave.
- Debug ioctls in `vcpu.c` interact with this file by changing breakpoint delegation.

## Risks
- Config bits are derived once from the effective ISA; changing ISA policy after first run is intentionally restricted.
- The file assumes host Smstateen support is probed correctly before exposing guest-controlled bits.

## Test/Build Signals
- No local diagnostics; effects are visible indirectly through guest exception routing, cache-block instructions, timer behavior, and AIA access.
