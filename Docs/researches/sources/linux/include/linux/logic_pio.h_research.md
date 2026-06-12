# Research: sources/linux/include/linux/logic_pio.h

## Purpose
Declares logical port I/O translation and indirect PIO support, allowing firmware-described hardware I/O ranges to map into CPU MMIO or indirect I/O windows.

## Important APIs/Data Structures
Flags distinguish `LOGIC_PIO_INDIRECT` and `LOGIC_PIO_CPU_MMIO`. `struct logic_pio_hwaddr` records firmware node, hardware start, logical I/O start, size, flags, host data, and host ops. `struct logic_pio_host_ops` defines byte/word/dword in/out and string I/O callbacks. Public functions include `logic_pio_register_range`, `logic_pio_unregister_range`, translation helpers, and range lookup. Under `CONFIG_INDIRECT_PIO`, standard `inb/outb/ins*/outs*` may map to logical implementations.

## Control Flow
Drivers register a range, translation helpers convert firmware hardware addresses or CPU addresses to logical PIO tokens, and I/O accessors dispatch to host ops for indirect ranges or map to CPU MMIO ranges.

## Dependencies
Includes `linux/fwnode.h`; relies on `list_head`, resource-size types, and architecture I/O limit macros supplied by included or includer context.

## Integration Points
Used by host bridge or LPC-style drivers that expose non-native I/O port space. Firmware nodes identify which range owns a hardware address.

## Risks
The indirect PIO reserved size reduces `MMIO_UPPER_LIMIT`. Range overlaps or incorrect sizes can cause wrong translations. Macro replacement of `inb/outb` only occurs if architecture headers have not already defined them.

## Test/Build Signals
`CONFIG_INDIRECT_PIO` builds exercise accessor declarations and macro overrides. Runtime signals include correct registration, translation, and host callback invocation for all data widths.
