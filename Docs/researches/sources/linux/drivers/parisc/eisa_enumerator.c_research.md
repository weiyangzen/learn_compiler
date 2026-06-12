# Research: sources/linux/drivers/parisc/eisa_enumerator.c

## Purpose
`eisa_enumerator.c` reads the PA-RISC EISA EEPROM image, verifies configured boards, enables slots, parses per-function configuration records, reserves I/O and memory resources, configures interrupt trigger polarity, and applies port-initialization commands.

## Important APIs/Data Structures
- `eisa_enumerator()` is the exported entry point used by `eisa.c`; it returns the number of slots or a negative error.
- `struct eeprom_header` and `struct eeprom_eisa_slot_info` describe the EEPROM layout from `asm/eisa_eeprom.h`.
- `configure_memory()`, `configure_irq()`, `configure_dma()`, `configure_port()`, and `configure_port_init()` parse individual function sections.
- `print_eisa_id()` converts encoded EISA IDs into strings used for resource names and diagnostics.

## Control Flow
`eisa_enumerator()` copies `HPEE_MAX_LENGTH` bytes from EEPROM MMIO with `gsc_readb()`, reads the header slot count, then iterates slot records. `init_slot()` optionally reads the board ID from the slot's EPI port, compares it with the EEPROM ID, and enables boards that support enable control. `parse_slot_config()` walks function records by length, reads the choice/info byte, skips disabled or free-form functions, then conditionally parses type, memory, IRQ, DMA, port, and port-init sections in flag order. Parsed resources are requested under the EISA bus parents supplied by the adapter.

## Dependencies
The enumerator uses EISA EEPROM format constants, Linux resource management, `inb/outb/inw/outw/inl/outl` EISA port accessors, endian conversion helpers, GSC byte reads, and `eisa_make_irq_level/eisa_make_irq_edge()` from `eisa.c`.

## Integration Points
It is called during `eisa_probe()` before PIC initialization so EEPROM IRQ polarity can update `eisa_irq_level`. It attaches decoded I/O resources under the adapter's `io_space` and memory resources under `lmmio_space`, so later generic EISA drivers see conflicts and ownership. Slot verification interacts with actual EISA card read-ID hardware through the EPI port.

## Risks
The parser is tightly coupled to partially understood EEPROM records and explicitly lacks CRC/free-form support. Several resource-name strings are dynamically allocated and intentionally retained only if used by resources, making lifetime management subtle. Some port-init mask paths contain suspicious expressions where `inb()`/`inl()` arguments appear combined with masks inside the address expression. Length mismatch handling can abort enumeration after partially requested resources.

## Test/Build Signals
Runtime validation is mostly boot-time: "Enumerating EISA bus", per-slot logs with decoded IDs and resources, absence of length mismatch errors, and successful resource reservations. Hardware tests need slots with memory, IRQ, DMA, port, and port-init records, plus ISA cards using command-line or EEPROM edge-trigger settings.
