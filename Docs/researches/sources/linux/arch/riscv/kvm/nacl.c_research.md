# Research: sources/linux/arch/riscv/kvm/nacl.c

## Purpose
Handles optional SBI nested acceleration (NaCl) support for RISC-V KVM: capability probing, per-CPU shared-memory allocation, and enabling/disabling the firmware-backed fast paths.

## Important APIs/Data Structures
- Static keys: `kvm_riscv_nacl_available`, `sync_csr_available`, `sync_hfence_available`, `sync_sret_available`, `autoswap_csr_available`.
- `DEFINE_PER_CPU(struct kvm_riscv_nacl, kvm_riscv_nacl)`: per-CPU NaCl shared-memory descriptor.
- `__kvm_riscv_nacl_hfence()`: writes hfence commands into NaCl shared memory.
- Lifecycle: `kvm_riscv_nacl_init()`, `enable()`, `disable()`, `exit()`.

## Control Flow
- Init checks SBI version and extension presence, enables the top-level static key, probes individual NaCl features, then allocates zeroed per-CPU shared-memory pages.
- Per-CPU enable registers the shared-memory physical address with SBI.
- Disable unregisters shared memory, while exit frees per-CPU pages.
- HFENCE command emission scans shared-memory slots for a free entry and falls back to forcing a sync if the queue is full.

## Dependencies
- Depends on SBI NaCl extension IDs and helper wrappers from `asm/kvm_nacl.h`.
- Used by `main.c`, `vcpu.c`, `vcpu_config.c`, `tlb.c`, and `aia.c`.

## Integration Points
- Provides alternate CSR/hfence/sret execution paths for several KVM subsystems.
- The static keys let hot paths check NaCl feature presence cheaply.

## Risks
- Shared-memory queue exhaustion is handled with limited retry and warning output; sustained pressure could degrade flush behavior.
- Per-CPU registration must remain synchronized with CPU virtualization enable/disable paths.

## Test/Build Signals
- Capability discovery is reflected in `main.c` log output listing active NaCl features.
- Allocation failures or missing SBI support cleanly return `-ENOMEM`/`-ENODEV`.
