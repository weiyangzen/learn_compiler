# Research: sources/linux/arch/s390/kvm/Kconfig

## Purpose
- Declares the s390 KVM configuration surface in Kconfig, enabling the architecture’s virtualization host support and optional userspace-controlled VM mode.

## Important APIs and Data Structures
- `menuconfig VIRTUALIZATION`: s390-local menu gate for KVM options.
- `config KVM`: tristate host virtualization support that selects the generic and s390-relevant KVM capabilities.
- `config KVM_S390_UCONTROL`: optional bool enabling userspace-controlled VMs for CAP_SYS_ADMIN users.

## Control Flow
- Kconfig evaluation always defaults `VIRTUALIZATION` on, exposes `KVM` as built-in or module by default, and conditionally enables `KVM_S390_UCONTROL` only when `KVM` is selected.

## Dependencies
- Sources `virt/kvm/Kconfig` first, then layers s390-specific defaults and selects on top.

## Integration Points
- The selected symbols control whether `arch/s390/kvm/Makefile` builds `kvm.o` and whether userspace-controlled VM support is compiled in.

## Risks
- Kconfig `select`s pull in substantial generic KVM infrastructure; changing them alters host feature availability and dependency resolution.

## Test/Build Signals
- Menu visibility in `menuconfig`, generated `.config` symbols, and successful build of `arch/s390/kvm/` are the immediate signals.
