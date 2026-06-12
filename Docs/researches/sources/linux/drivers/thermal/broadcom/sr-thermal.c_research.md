# Research: sources/linux/drivers/thermal/broadcom/sr-thermal.c

## Purpose
This driver registers thermal zones for enabled Broadcom Stingray TMON blocks and reads their temperature registers from a shared memory range.

## Important APIs/Data Structures
`struct sr_thermal` owns the remapped register base and a fixed array of `struct sr_tmon`. Each `sr_tmon` records a TMON id and back-pointer. `sr_get_temp()` reads `SR_TMON_TEMP_BASE(id)` directly.

## Control Flow
Probe allocates state, gets the MMIO resource, maps it with `devm_memremap()`, reads `brcm,tmon-mask`, and loops over up to six possible sensors. For each bit set in the mask, it clears the temperature register, initializes a `sr_tmon`, and registers a matching thermal-of zone index.

## Dependencies
The file uses platform resources, device properties, OF matching, MMIO-style memory access, and thermal-of zone registration.

## Integration Points
The compatible string is `"brcm,sr-thermal"`. The `brcm,tmon-mask` property determines which zones appear and must match thermal-zone indexes in DT.

## Risks
The driver assumes memory can be mapped with `MEMREMAP_WB`; this is unusual for device registers and depends on platform semantics. Wrong masks can skip sensors or register zones without DT policy. There is no IRQ or calibration logic.

## Test/Build Signals
Build with `CONFIG_BCM_SR_THERMAL`. Runtime signals are one zone per mask bit, no resource mapping errors, and sane temperature values after the initial register flush.
