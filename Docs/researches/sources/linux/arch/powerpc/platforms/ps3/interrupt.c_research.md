# Research: sources/linux/arch/powerpc/platforms/ps3/interrupt.c

## Purpose
This file implements the PS3 interrupt virtualization layer. It maps LV1 outlets to Linux virqs, manages per-thread interrupt status/mask bitmaps required by the hypervisor, and exposes helper APIs for system-bus event interrupts, IO interrupts, VUART interrupts, SPE interrupts, and PS3 IPIs.

## Important APIs/Data Structures
- `struct ps3_bmp` is the HV-shared status/mask bitmap block for one thread.
- `struct ps3_private` stores the bitmap, PPE/thread identity, and IPI masks per CPU.
- `ps3_irq_plug_setup()` / `ps3_irq_plug_destroy()` are the generic outlet-to-virq helpers.
- `ps3_event_receive_port_setup()`, `ps3_sb_event_receive_port_setup()`, `ps3_io_irq_setup()`, `ps3_vuart_irq_setup()`, and `ps3_spe_irq_setup()` build specialized interrupt sources on top.
- `ps3_get_irq()` is the platform `ppc_md.get_irq` implementation.

## Control Flow
`ps3_init_IRQ()` creates a nomap IRQ domain, initializes each CPU's `ps3_private` block, obtains the LV1 PPE and thread identifiers, and registers the physical address of each bitmap with `lv1_configure_irq_state_bitmap()`. It then installs `ps3_get_irq()` into `ppc_md`.

Most interrupt source setup flows call `ps3_virq_setup()` to create a Linux virq tied to a target CPU and to install `ps3_irq_chip`. Generic plug setup then binds the outlet to the PPE/thread/plug triple with `lv1_connect_irq_plug_ext()`. Specialized helpers first construct or configure an LV1 outlet, then delegate to the generic plug logic.

At interrupt-delivery time, `ps3_get_irq()` reads the current CPU's status-and-mask bitmap, optionally prioritizes debug-break IPIs, finds the highest-priority set plug using `cntlzd`, acknowledges IPI interrupts directly, and returns the chosen plug number as the virq.

## Dependencies
- LV1 interrupt and event-port hypercalls.
- PowerPC IRQ domain and irq-chip infrastructure.
- PS3 memory translation helpers to hand the hypervisor physical bitmap addresses.

## Integration Points
- Used by PS3 device registration and system-bus drivers for event and IO interrupts.
- Supplies the IPI registration hooks referenced by PS3 SMP code.
- Shutdown support calls `ps3_shutdown_IRQ()` to detach a CPU's bitmap on teardown.

## Risks
- The implementation intentionally constrains usable plugs to a small range, with `PS3_PLUG_MAX` set to `63`.
- Several teardown paths differ subtly because some LV1 destructors already destroy the plug while others do not.
- The code assumes a system-wide unique relationship between plug values and Linux virqs, which simplifies logic but reduces flexibility.

## Test/Build Signals
- The IRQ domain is created with `irq_domain_create_nomap()`, matching the `IRQ_DOMAIN_NOMAP` Kconfig selection.
- Numerous helpers are exported for PS3 drivers and subsystems.
- Runtime setup is observable through `ppc_md.get_irq = ps3_get_irq`.
