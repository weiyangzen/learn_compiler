# Research: sources/linux/drivers/firmware/google/memconsole-coreboot.c

## Purpose
Exports the coreboot CBMEM console ring buffer as `/sys/firmware/log`.

## Important APIs/data structures
`cbmem_cons` describes the coreboot console header, cursor, and body. `CURSOR_MASK` and `OVERFLOW` decode ring-buffer state. Globals store the remapped console and stable size.

## Control flow
Probe maps the header to read size once, remaps the full console buffer with device-managed mapping, installs `memconsole_coreboot_read()` through `memconsole_setup()`, and initializes common sysfs. Reads linearize the ring buffer in logical order.

## Dependencies
Depends on the coreboot bus, `memconsole` common helpers, memremap, memory_read_from_buffer, and CBMEM console tag `0x17`.

## Integration points
Binds to coreboot devices produced by `coreboot_table.c` and uses `memconsole.c` for shared sysfs exposure.

## Risks
Firmware may write the ring while Linux reads it; comments accept rare harmless races. Size is latched once to avoid runtime overrun attacks through mutable firmware memory.

## Test/build signals
Built with `CONFIG_GOOGLE_MEMCONSOLE_COREBOOT`. Runtime signal is `/sys/firmware/log` containing coreboot firmware log content.
