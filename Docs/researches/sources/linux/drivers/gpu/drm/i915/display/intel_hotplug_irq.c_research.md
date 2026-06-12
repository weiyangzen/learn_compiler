# Research: sources/linux/drivers/gpu/drm/i915/display/intel_hotplug_irq.c

## Purpose
Implements platform-specific HPD interrupt decoding and HPD hardware programming. It maps raw display/PCH interrupt registers to generic HPD pin masks and installs platform-specific callbacks for enabling HPD detection and IRQ masks.

## Important APIs and Data Structures
Public functions include `i9xx_hpd_irq_ack()`, `i9xx_hpd_irq_handler()`, `ibx_hpd_irq_handler()`, `ilk_hpd_irq_handler()`, `bxt_hpd_irq_handler()`, `gen11_hpd_irq_handler()`, `xelpdp_pica_irq_handler()`, `icp_irq_handler()`, `spt_irq_handler()`, `i915_hotplug_interrupt_update_locked()`, `i915_hotplug_interrupt_update()`, `intel_hpd_enable_detection()`, `intel_hpd_irq_setup()`, and `intel_hotplug_irq_init()`. Static HPD bit tables such as `hpd_ilk`, `hpd_bxt`, `hpd_gen11`, `hpd_xelpdp`, `hpd_icp`, and `hpd_mtp` map `enum hpd_pin` values to register bits. `struct intel_hotplug_funcs` stores platform callbacks.

## Control Flow
`intel_hotplug_irq_init()` selects HPD pin tables and `display->funcs.hotplug` based on GMCH, display version, and PCH type. IRQ handlers read or acknowledge platform registers, call `intel_get_hpd_pins()` to accumulate `pin_mask` and `long_mask`, then call `intel_hpd_irq_handler()`. HPD setup callbacks compute enabled IRQ masks from present encoders and per-pin storm state, program interrupt masks, and configure hotplug-detect registers.

## Dependencies
Depends on `intel_de` MMIO helpers, display interrupt helpers, hotplug generic handling, AUX/GMBUS IRQ handlers, display register definitions, encoder iteration, PCH/display version feature macros, and BIOS HPD inversion data for some platforms.

## Integration Points
This file is the bridge from hardware-specific interrupt registers into `intel_hotplug.c`. It also controls interrupt masks through helpers such as `ibx_display_interrupt_update()`, `bdw_update_port_irq()`, `ilk_update_display_irq()`, and direct `intel_de_rmw()` writes to hotplug control registers.

## Risks
Register bit mapping is platform-sensitive; selecting the wrong HPD table or long-pulse decode function will route events to the wrong connector or misclassify short pulses. Some handlers also dispatch AUX or GMBUS IRQs, so missing trigger masks can break unrelated sideband traffic. The visible source includes duplicated lines in `xelpdp_pica_irq_handler()`, `gen11_port_hotplug_long_detect()`, and `spt_hpd_enable_detection()`, which are build/review risks in this snapshot.

## Test and Build Signals
Important coverage includes platform builds for GMCH, IBX/CPT/SPT/ICP/MTP/DG1/DG2, Gen11, and Xe LPDP paths; HPD interrupt storm tests; DP AUX interrupt tests; GMBUS IRQ tests; and compile checks that catch duplicate declarations or accidental statement duplication.
