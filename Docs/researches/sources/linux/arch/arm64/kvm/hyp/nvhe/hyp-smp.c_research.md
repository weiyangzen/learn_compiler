# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/hyp-smp.c

## Purpose
This file provides the nVHE-private copies of CPU topology and per-CPU base translation needed by EL2 code after it stops trusting normal kernel address mappings directly.

## Important APIs/data structures
- `hyp_cpu_logical_map[NR_CPUS]` stores MPIDR-style hardware IDs for CPUs that were online when KVM initialized.
- `kvm_arm_hyp_percpu_base[NR_CPUS]` stores host-provided per-CPU hyp bases.
- `cpu_logical_map()` returns the stored hardware ID.
- `__hyp_per_cpu_offset()` converts a CPU’s stored base to an offset relative to `__per_cpu_start`.

## Control flow
- There is no complex flow; both exported helpers are simple lookups with bounds checks.
- `__hyp_per_cpu_offset()` converts the stored base through `kern_hyp_va()` before subtracting the ELF-local per-CPU base symbol, which is how EL2 code derives the offset needed by percpu accessors.

## Dependencies
- Uses KVM hyp address translation helpers from `asm/kvm_hyp.h` and layout symbols from `asm/kvm_mmu.h`.
- Assumes `hyp_cpu_logical_map` and `kvm_arm_hyp_percpu_base` are populated during initialization from host-controlled setup code outside this file.

## Integration points
- `psci-relay.c` uses `cpu_logical_map()` to resolve PSCI `CPU_ON` MPIDRs into logical CPU indices.
- Generic nVHE per-CPU assembly and C code depend on `__hyp_per_cpu_offset()` to make percpu symbols work in the hyp VA space.

## Risks
- The file intentionally only covers CPUs online at KVM init, so later-onlined CPUs are unsupported and should be blocked elsewhere.
- If the host-provided per-CPU bases are wrong, all EL2 percpu accesses on that CPU become silently misaddressed.

## Test/build signals
- Both helpers use `BUG_ON()` for out-of-range CPU indices, making invalid topology assumptions fail loudly.
- `__ro_after_init` on both arrays indicates they are expected to become immutable after early setup.
