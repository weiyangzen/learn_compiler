# Research: sources/linux/drivers/gpu/drm/i915/i915_irq.c

## Purpose
This file implements top-level i915 interrupt installation, reset, dispatch, suspend/resume, and display-interface glue across multiple Intel GPU generations.

## Important APIs and Data Structures
Public APIs include `intel_irq_init()`, `intel_irq_fini()`, `intel_irq_install()`, `intel_irq_uninstall()`, `intel_irq_suspend()`, `intel_irq_resume()`, `intel_irqs_enabled()`, `intel_synchronize_irq()`, and `intel_synchronize_hardirq()`. Shared helpers operate on `struct i915_irq_regs` and `struct i915_error_regs`. The exported display bridge is `i915_display_irq_interface`.

## Control Flow
Initialization prepares L3 parity work and GuC PM event bits. `intel_irq_install()` marks IRQs enabled, resets hardware interrupt state, requests the PCI IRQ using a generation-selected handler, and runs the matching postinstall hook. Handler selection is based on graphics version and platform: legacy gen2/3, gen4/i965, gen5-7 ILK-style, Valleyview, gen8, Cherryview, gen11, and DG1/Xe-LP tile interrupt paths. Each handler first checks `irqs_enabled`, disables or samples master interrupt state, acknowledges source registers, dispatches GT, RPS, display, hotplug, audio, and error handlers, then reenables master control and updates PMU interrupt counts.

## Dependencies
The file depends on display IRQ/hotplug/LPE audio helpers, GT interrupt and RPS handlers, uncore MMIO access, PCI IRQ retrieval, DRM warning/print helpers, workqueues, and platform/version predicates.

## Integration Points
Display code uses `i915_display_irq_interface` to query and synchronize IRQ state. GT code receives engine, breadcrumb, GuC, and RPS events through generation-specific handlers. Driver load, remove, runtime suspend, and resume call the install/uninstall/reset/postinstall APIs.

## Risks
Interrupt ordering is hardware-sensitive: master enables must be disabled, identity bits sampled/cleared, and sources processed in the expected order to avoid lost or stuck interrupts. Some legacy error bits cannot clear and must be masked. DG1 currently handles only tile 0. Runtime PM assertions are disabled in handlers because suspend synchronizes IRQs externally.

## Test/Build Signals
Signals include successful boot on representative generations, no shared-IRQ false positives, working display hotplug/vblank/audio interrupts, GT request completion, RPS interrupts, suspend/resume interrupt restoration, and absence of stuck IIR/EIR warnings. Build depends on the register definitions and generation-specific display/GT helper symbols.
