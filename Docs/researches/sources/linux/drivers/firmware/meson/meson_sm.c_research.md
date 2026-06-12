# Research: sources/linux/drivers/firmware/meson/meson_sm.c

## Purpose
Implements the Amlogic Meson secure monitor interface, including generic SMC calls, shared-memory read/write helpers, child device population, and a serial sysfs attribute.

## Important APIs/data structures
`meson_sm_chip` describes shared-memory size, SMC IDs, and command mapping. `meson_sm_firmware` stores chip data and remapped shared-memory bases. Exports `meson_sm_call()`, `meson_sm_call_read()`, `meson_sm_call_write()`, and `meson_sm_get()`.

## Control flow
Probe matches chip data, maps secure-monitor input/output shared memory by issuing base-query SMCs, stores firmware data, populates child OF devices, and exposes `serial`. Read/write helpers copy through shared memory and then execute command-specific SMCs.

## Dependencies
Uses ARM SMCCC, OF platform devices, ioremap_cache, sysfs device groups, and public Meson secure-monitor firmware headers.

## Integration points
Other Meson drivers obtain the firmware handle through `meson_sm_get()` and call exported secure-monitor helpers.

## Risks
SMC return values and shared-memory addresses are firmware-controlled. The file contains an oddly spaced include line for `linux/slab.h`, which is cosmetic but visible in build hygiene.

## Test/build signals
Built with `CONFIG_MESON_SM`. Runtime signal is `secure-monitor enabled`, child device population, successful serial read, and exported helper use by efuse/power clients.
