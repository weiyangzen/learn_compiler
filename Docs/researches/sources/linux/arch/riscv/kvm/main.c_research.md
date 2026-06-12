# Research: sources/linux/arch/riscv/kvm/main.c

## Purpose
Top-level initialization and teardown for RISC-V KVM. It validates platform requirements, probes optional acceleration/features, and registers the architecture backend with generic KVM.

## Important APIs/Data Structures
- `kvm_riscv_vsstage_tlb_no_gpa`: static key for an Andes-specific VS-stage TLB quirk.
- `kvm_arch_enable_virtualization_cpu()` / `disable_virtualization_cpu()`: per-CPU entry/exit setup for virtualization mode.
- `riscv_kvm_init()` / `riscv_kvm_exit()`: module init/exit.

## Control Flow
- Init validates host hypervisor extension, SBI version, and RFENCE support.
- It initializes optional NaCl acceleration, detects G-stage paging mode and VMID width, initializes AIA, logs capabilities, enables vendor quirks, registers perf callbacks, and finally calls `kvm_init()`.
- Per-CPU enable writes delegation and counter CSRs, clears `HVIP`, and enables AIA; disable performs the inverse in a safer order to avoid spurious interrupts.

## Dependencies
- Relies on `gstage.c`, `nacl.c`, `aia.c`, and VMID/perf helpers outside this subset.
- Uses SBI probing and cached vendor/arch ID helpers.

## Integration Points
- All listed KVM subsystems are effectively rooted here; failed init tears them back down through `kvm_riscv_teardown()`.
- The Andes quirk static key affects TLB logic in `tlb.c`.

## Risks
- Initialization order matters: AIA and NaCl probe failures require exact cleanup sequencing.
- Runtime requirement checks are broader than Kconfig checks, so unsupported platforms fail only at module init.
- The vendor quirk is hard-coded to one marchid pattern; future variants may need expansion.

## Test/Build Signals
- Kernel log messages provide explicit capability signals: hypervisor presence, NaCl features, G-stage mode, VMID bits, and AIA availability.
- `kvm_init()` success is the final build/runtime integration checkpoint.
