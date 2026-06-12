# Research: sources/linux/arch/parisc/kernel/pdc_cons.c

## Purpose
`pdc_cons.c` provides the PA-RISC early console that writes through PDC firmware before normal console drivers are ready. It is intentionally small: its job is to give the kernel reliable boot-time text output and optional KGDB polling I/O using firmware IODC entry points.

## Important APIs/Data Structures
The main write path is `pdc_console_write`, which loops on `pdc_iodc_print`. The early-console registration hook is `pdc_earlycon_setup`, exported through `EARLYCON_DECLARE(pdc, ...)`. When `CONFIG_KGDB` is enabled, the file also defines `kgdb_pdc_read_char`, `kgdb_pdc_write_char`, and `kgdb_pdc_io_ops`. The important data structure outside this file is firmware `PAGE0`, whose `mem_cons` and `mem_kbd` descriptors describe console and keyboard channels.

## Control Flow
Once an `earlycon=pdc` boot path selects this backend, `pdc_earlycon_setup` runs. If firmware marks the console as duplex, it mirrors the output descriptor into the keyboard descriptor so input uses the same channel. It then installs `pdc_console_write` into the early console structure, marks the port as big-endian MMIO style for serial-core bookkeeping, and optionally registers the KGDB polling module. Later writes simply loop until `pdc_iodc_print` has consumed the entire buffer.

## Dependencies
The file depends on Linux early console and console-core infrastructure, PA-RISC `PAGE0` layout, and PDC/IODC firmware helpers from `<asm/pdc.h>`. KGDB support is optional and only compiled when enabled.

## Integration Points
This backend sits at the very earliest end of the console stack, before real serial or framebuffer drivers take over. It also integrates with KGDB's polled I/O abstraction so low-level debugging can reuse firmware input on systems where that is the only available console path during early bring-up.

## Risks
Because it relies on firmware, any IODC/PDC quirks directly affect kernel visibility during boot and debugging. The write path assumes `pdc_iodc_print` eventually makes forward progress; if firmware stalls or partially consumes data indefinitely, early output can hang. The KGDB write hook intentionally suppresses echo, so debugging expectations depend on another console path showing output.

## Test/Build Signals
The obvious runtime signal is early boot text appearing before full console initialization. Successful `earlycon=pdc` parsing, correct duplex-console handling, and working KGDB polling on supported systems are the key integration signals. Build-time validation is minimal: the file is small and mainly depends on the early console macro and firmware headers matching expected structures.
