# Research: sources/linux/drivers/char/xillybus/xillybus_of.c

## Purpose
Provides the Open Firmware / platform-device transport frontend for Xillybus. It binds a device-tree node to the generic Xillybus core by mapping registers, requesting an IRQ, and delegating discovery and teardown.

## Important APIs/Data Structures
- `xillybus_of_match[]`: OF match table for current and deprecated compatibles.
- `xilly_drv_probe()`: platform probe that creates the endpoint, maps MMIO, requests the IRQ, and launches generic discovery.
- `xilly_drv_remove()`: remove callback that delegates teardown to the core.
- `struct platform_driver xillybus_platform_driver`: transport registration object.

## Control Flow
When a matching OF node appears, probe allocates a generic endpoint with `xillybus_init_endpoint()`, stores it in device drvdata, sets ownership, maps BAR-like platform registers with `devm_platform_ioremap_resource()`, obtains the platform IRQ, registers `xillybus_isr()` as the interrupt handler, and then calls `xillybus_endpoint_discovery()`. Remove fetches the endpoint from drvdata and calls `xillybus_endpoint_remove()`.

## Dependencies
- Platform-device and OF matching infrastructure.
- The generic Xillybus core for endpoint allocation, ISR logic, discovery, and teardown.
- A hardware description that provides one MMIO resource and one IRQ.

## Integration Points
This file is a thin transport shim between device-tree enumeration and `xillybus_core.c`. It contributes no protocol logic of its own; its job is to present the core with mapped registers and an interrupt line.

## Risks
Probe assumes the OF node is fully described and that the IRQ is exclusive enough for `xillybus_isr()`. Any mismatch in resources, compatibles, or interrupt polarity will fail discovery before the core gets a chance to validate the FPGA protocol.

## Test/Build Signals
Build signals are clean OF table registration and successful linkage against the core exports. Runtime signals include successful probe on matching compatibles, IRQ registration, IDT discovery, and proper cleanup on remove.
