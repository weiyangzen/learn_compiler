# Research: sources/linux/arch/riscv/kvm/Kconfig

## Purpose
Declares the RISC-V KVM configuration entry points and the platform prerequisites for enabling virtualization support.

## Important APIs/Data Structures
- `menuconfig VIRTUALIZATION`: outer menu gate.
- `config KVM`: tristate option for RISC-V KVM host support.
- Dependency and select clauses for SBI, MMU, IRQ chip, MSI, dirty logging, generic KVM helpers, and perf integration.

## Control Flow
- If `VIRTUALIZATION` is disabled, the whole submenu is skipped.
- `KVM` becomes selectable only when `RISCV_SBI` and `MMU` are available.
- Enabling `KVM` pulls in generic KVM infrastructure and architecture support via `select`.

## Dependencies
- Includes `virt/kvm/Kconfig`.
- Requires hypervisor-relevant firmware and MMU capabilities indirectly through config dependencies.

## Integration Points
- Drives whether the Makefile and all RISC-V KVM objects are built.
- Encodes architectural assumptions consumed by `main.c`, especially SBI and MMU availability.

## Risks
- `select` usage can hide subsystem coupling; config changes elsewhere may inadvertently affect KVM buildability.
- The file only expresses coarse dependencies; finer runtime requirements are still checked in `main.c`.

## Test/Build Signals
- Menu visibility and successful `CONFIG_KVM` builds are the direct signals.
- Runtime probes in `main.c` complement, but do not replace, these build-time gates.
