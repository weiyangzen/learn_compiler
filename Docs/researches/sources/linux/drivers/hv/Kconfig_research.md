# Research: sources/linux/drivers/hv/Kconfig

## Purpose
This file defines Microsoft Hyper-V guest, VMBus, utility, balloon, root partition, and VTL support options.

## Important APIs/Data Structures
- `config HYPERV` enables core Hyper-V guest support with architecture-specific dependencies and selects paravirtualization and supporting infrastructure.
- `config HYPERV_VTL_MODE` enables booting Linux in a Virtual Trust Level context.
- `config HYPERV_TIMER` defaults on for x86 Hyper-V.
- `config HYPERV_UTILS`, `HYPERV_BALLOON`, and `HYPERV_VMBUS` enable guest integration drivers, ballooning, and VMBus.
- `config MSHV_ROOT` enables root partition support with 4 KB page-size and memory-management/eventfd dependencies.
- `config MSHV_VTL` enables VTL2 VMM-facing driver support with THP and MTRR constraints.

## Control Flow
- Kconfig presents all options under "Microsoft Hyper-V guest support".
- `HYPERV` is the base gate for VMBus, VTL mode, root partition, and timer support.
- `HYPERV_VMBUS` defaults to the value of `HYPERV`, so normal guest builds get VMBus unless changed.
- Root and VTL driver options add stronger platform and memory-management constraints and feed the Makefile's object lists.

## Dependencies
- x86 Hyper-V requires local APIC and hypervisor guest support; arm64 requires little-endian CPU mode.
- Utility drivers require VMBus, connector, NLS, and optional PTP clock support.
- Root partition support depends on `PAGE_SIZE_4KB`, `EVENTFD`, `VIRT_XFER_TO_GUEST_WORK`, `HMM_MIRROR`, and `MMU_NOTIFIER`.
- VTL support depends on x86_64 VTL mode, VMBus, THP, no MTRR, and offstack cpumasks.

## Integration Points
- Feeds `CONFIG_HYPERV*` and `CONFIG_MSHV*` symbols into `drivers/hv/Makefile`.
- Selects architecture/platform helpers needed by lower-level Hyper-V code.
- Defines mutually constrained modes: normal guest VMBus, root partition, and VTL2 support.

## Risks
- Enabling VTL mode changes boot assumptions; the help states such a kernel must run at VTL2 and not as a normal guest.
- `MSHV_ROOT` is constrained to 4 KB pages because the hypervisor interface operates on 4 KB pages; relaxing that would break assumptions in root partition memory handling.
- `MSHV_VTL` forbids MTRR because VTL0 controls MTRRs, so x86 platform configuration matters.

## Test/Build Signals
- `CONFIG_HYPERV_VMBUS` builds the VMBus driver stack that includes `channel.c`.
- `CONFIG_HYPERV_UTILS`, `CONFIG_HYPERV_BALLOON`, `CONFIG_MSHV_ROOT`, and `CONFIG_MSHV_VTL` select additional object groups in the Makefile.
- Misconfigured architecture or memory options hide or reject the corresponding Hyper-V options.
