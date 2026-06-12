# Research: sources/linux/arch/alpha/kernel/sys_dp264.c

## Purpose
Implements Alpha board support for the Tsunami-family DP264 derivatives: `DP264`, `Monet`, `Webbrick`, `Clipper`, and `Shark`. The file primarily binds board-specific interrupt routing, PCI IRQ swizzling, minor platform setup, and machine-vector registration into Alpha's `struct alpha_machine_vector` contract.

## Important APIs/Data Structures
- `struct alpha_machine_vector dp264_mv`, `monet_mv`, `webbrick_mv`, `clipper_mv`, `shark_mv`: board descriptors consumed by Alpha boot/setup code.
- IRQ handlers and helpers: `tsunami_update_irq_hw`, `dp264_enable_irq`, `clipper_enable_irq`, `cpu_set_irq_affinity`, `dp264_device_interrupt`, `dp264_srm_device_interrupt`, `clipper_srm_device_interrupt`.
- PCI routing hooks: `dp264_map_irq`, `monet_map_irq`, `webbrick_map_irq`, `clipper_map_irq`, `monet_swizzle`.
- Init hooks: `dp264_init_irq`, `clipper_init_irq`, `dp264_init_pci`, `monet_init_pci`, `clipper_init_pci`, `webbrick_init_arch`.

## Control Flow
Boot-time setup reaches one of the machine vectors, which points `init_arch`, `init_irq`, and `init_pci` at this file's hooks. IRQ initialization sets up Tsunami interrupt state and can swap `alpha_mv.device_interrupt` to SRM-oriented dispatchers when firmware owns parts of interrupt delivery. At runtime, device interrupts are decoded from platform vectors, optionally forwarded to ISA helpers, and acknowledged or affinity-routed through Tsunami interrupt registers. PCI enumeration later calls the `pci_map_irq` and `pci_swizzle` hooks to translate slot/pin combinations into Linux IRQ numbers.

## Dependencies
- Linux PCI and IRQ core headers plus Alpha low-level headers such as `asm/irq.h`, `asm/io.h`, `asm/core_tsunami.h`, and MMU context definitions.
- Shared Alpha helpers from other arch files, including `common_init_rtc`, `common_init_pci`, `locate_and_init_vga`, `isa_device_interrupt`, `tsunami_init_arch`, `tsunami_machine_check`, and `tsunami_kill_arch`.
- SRM presence flags and global `alpha_mv` mutation during early init.

## Integration Points
- Exports no generic symbols; integration is through machine-vector registration and `ALIAS_MV(dp264)`.
- `setup_arch`/Alpha platform selection chooses among the machine vectors at boot.
- PCI core calls the mapping hooks during bus scan.
- Generic IRQ code calls the installed chip callbacks and affinity helper.

## Risks
- The file multiplexes five close but non-identical boards; wrong vector selection would silently route PCI interrupts incorrectly.
- SRM vs non-SRM dispatch is runtime-switched, so firmware assumptions remain a compatibility risk.
- `webbrick_init_arch` changes scatter-gather alignment behavior for a single-hose machine; regressions there would be subtle DMA issues rather than obvious boot failures.
- `dp264_device_interrupt` and the routing tables are hardware-specific and difficult to validate without platform access.

## Test/Build Signals
- Compiles as Alpha kernel board-support C and contributes only through the selected machine vector.
- Successful builds should resolve Tsunami support symbols and machine-vector references.
- Runtime signals are booting the named boards, receiving PCI/ISA interrupts, and enumerating devices with correct IRQ assignments.
