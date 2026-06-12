# Research: sources/linux/arch/riscv/kvm/aia.c

## Purpose
Implements host-side RISC-V AIA plumbing for KVM: CSR save/restore helpers, interrupt visibility, per-CPU guest external interrupt (HGEI) allocation, and global enable/disable/init hooks.

## Important APIs/Data Structures
- `struct aia_hgei_control`: per-CPU lock, free bitmap, and VCPU owner table for HGEI lines.
- `kvm_riscv_vcpu_aia_*` helpers: flush/sync interrupt state, check pending AIA interrupts, update `HVIP/HVICTL`, and load/put AIA CSR state.
- `kvm_riscv_vcpu_aia_rmw_topei()` and `kvm_riscv_vcpu_aia_rmw_ireg()`: CSR emulation entry points shared with virtual instruction handling.
- `kvm_riscv_aia_alloc_hgei()` / `kvm_riscv_aia_free_hgei()`: bind guest interrupt files to VCPUs on a host CPU.
- Global controls: `kvm_riscv_aia_enable()`, `disable()`, `init()`, `exit()`.

## Control Flow
- VCPU entry/exit paths call load/put helpers to move guest AIA CSR state between memory and hardware/NaCl shared memory.
- Pending external interrupt checks first verify AIA availability and guest enables, then defer to IMSIC state when the in-kernel irqchip is initialized.
- HGEI allocation tracks ownership in per-CPU bitmaps; the SGEI interrupt handler clears `HGEIE` bits and kicks owning VCPUs.
- Global init probes `SxAIA`, derives usable HGEI lines and guest MSI IDs from hardware state plus IMSIC global config, initializes per-CPU state, registers the KVM device ops from `aia_device.c`, and flips the static key.

## Dependencies
- Uses IMSIC global config helpers from the generic irqchip layer.
- Calls into listed IMSIC/device code for per-VCPU state transitions and device registration.
- Uses NaCl helpers when SBI nested acceleration is available.

## Integration Points
- VCPU run code uses this file for AIA CSR load/save and interrupt visibility.
- `vcpu_insn.c` routes AIA CSR emulation here.
- `aia_device.c` and `aia_imsic.c` depend on its HGEI allocation and global availability state.

## Risks
- HGEI ownership and interrupt enable bookkeeping are concurrency-sensitive; races can strand a VS-file or lose a kick.
- The code has separate 32-bit and 64-bit CSR paths, increasing architecture-specific regression risk.
- Disabling AIA walks owner tables and releases resources while interrupts are live, so lock ordering mistakes would be costly.

## Test/Build Signals
- Built whenever KVM is enabled; runtime availability still depends on `SxAIA`.
- Successful device-op registration, SGEI IRQ request, and VCPU migration across CPUs are key behavioral signals.
- Traceable failures include `KVM_EXIT_FAIL_ENTRY_NO_VSFILE` and explicit `kvm_err()` logs during init.
