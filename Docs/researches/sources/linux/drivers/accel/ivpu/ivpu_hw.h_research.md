# Research: sources/linux/drivers/accel/ivpu/ivpu_hw.h

## Purpose
Defines the top-level hardware abstraction surface for IVPU power, boot, IRQ, and address-range management, plus the shared `struct ivpu_hw_info`.

## Important APIs/Data Structures
- `struct ivpu_addr_range` describes inclusive-exclusive VPU address windows.
- `struct ivpu_hw_info` stores IRQ handler function pointers, firmware/runtime/global/user/shave/dma ranges, PLL ratios and profiling frequency, hardware-scheduler priority-band settings, tile/sku/config metadata, DMA width, D0i3 timestamps, and a firewall IRQ counter.
- Public lifecycle APIs: `ivpu_hw_init`, `ivpu_hw_power_up`, `ivpu_hw_power_down`, `ivpu_hw_reset`, and `ivpu_hw_boot_fw`.
- IRQ/public utility APIs: `ivpu_irq_handlers_init`, `ivpu_hw_irq_enable`, `ivpu_hw_irq_disable`, `ivpu_hw_irq_handler`, `ivpu_hw_uses_ecc_mca_signal`.
- Inline wrappers delegate to BTRS and host-IP layers for frequency, idle state, telemetry, IPC FIFO access, and doorbells.

## Control Flow
This header sketches the hardware-control sequence used by the driver:
1. Initialize hardware metadata and ranges.
2. Power up and configure host/IP blocks.
3. Boot firmware.
4. Enable and service interrupts.
5. Query telemetry or idle state as needed.
6. Reset and power down during suspend or recovery.

## Dependencies
- Includes `ivpu_drv.h`, `ivpu_hw_btrs.h`, and `ivpu_hw_ip.h`.
- Depends on lower layers to implement the actual register programming.

## Integration Points
- Used heavily by probe, PM, firmware boot, debugfs, and IPC code.
- The inline wrappers keep higher layers agnostic about whether a behavior lives in BTRS or host-IP code.

## Risks
- `struct ivpu_hw_info` is the shared state hub for multiple low-level modules, so inconsistent initialization would cascade.
- Function-pointer IRQ dispatch requires `ivpu_irq_handlers_init` to run before interrupts are enabled.

## Test/Build Signals
- Build signal is wide due to cross-module use of these declarations.
- Runtime signals are stable power sequencing, correct range setup, valid telemetry, and functioning interrupt dispatch.
