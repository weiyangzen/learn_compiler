# Research: sources/linux/drivers/comedi/drivers/addi_apci_3xxx.c

## Purpose
This file is a family driver for many ADDI-DATA APCI-3000/3002/3003/3006/3010/3016/3100/3106/3110/3116/3500 boards. It uses a large board descriptor table to expose different mixes of analog input, analog output, digital input, digital output, and TTL I/O capabilities over one implementation.

## Important APIs/Data Structures
- `struct apci3xxx_boardinfo` plus the large `apci3xxx_boardtypes[]` table: drives all capability differences such as AI channel count, resolution, timing units, AO availability, and digital features.
- `struct apci3xxx_private`: caches AI timing base and timer divisor.
- AI path: `apci3xxx_ai_setup()`, `apci3xxx_ai_eoc()`, `apci3xxx_ai_insn_read()`, `apci3xxx_ai_ns_to_timer()`, `apci3xxx_ai_cmdtest()`, `apci3xxx_ai_cmd()`, `apci3xxx_ai_cancel()`, `apci3xxx_irq_handler()`.
- AO path: `apci3xxx_ao_eoc()`, `apci3xxx_ao_insn_write()`.
- Digital/TTL handlers: `apci3xxx_di_insn_bits()`, `apci3xxx_do_insn_bits()`, `apci3xxx_dio_insn_config()`, `apci3xxx_dio_insn_bits()`.
- Lifecycle: `apci3xxx_reset()`, `apci3xxx_auto_attach()`, `apci3xxx_detach()`.

## Control Flow
Auto-attach resolves the board descriptor from the PCI ID table, allocates private state, enables PCI, maps BAR2 as I/O ports and BAR3 as MMIO, optionally requests a shared IRQ, computes how many subdevices the chosen board needs, allocates them, and instantiates only the features listed in the descriptor. AI boards get an analog-input subdevice; some variants add AO, digital input/output, or a 24-bit TTL DIO subdevice. The reset path clears start commands, IRQ flags, FIFO contents, and temporarily disables the IRQ line around that cleanup.

Synchronous AI reads call `apci3xxx_ai_setup()` to clear FIFO state, program channel/range/reference selection, and set a one-step sequence length, then start a conversion and poll for EOS with `comedi_timeout()`. Async AI support is intentionally limited: command test accepts only a single-channel scan model and uses `apci3xxx_ai_ns_to_timer()` to quantize conversion timing into one of the board-supported units. `apci3xxx_ai_cmd()` writes the chosen time base and divisor into MMIO registers and starts continuous acquisition. The IRQ handler simply looks for a board interrupt flag, clears it, reads one analog value, pushes it to the Comedi buffer, and signals end-of-acquisition immediately.

AO writes select range, write a packed channel/value word, poll for transfer completion, and update software readback. TTL DIO is asymmetric: port 0 is always input, port 1 always output, and port 2 is configurable as a whole 8-bit block.

## Dependencies
- Comedi PCI, timeout, readback, and async helpers.
- Linux MMIO and IRQ APIs.

## Integration Points
This driver centralizes many board variants behind one table-driven attach path, making `board_ptr` the main source of runtime policy. It also mixes MMIO for analog operations with I/O-port access for digital/TTL blocks, so it touches several Comedi and kernel resource styles at once.

## Risks
- The source comments explicitly admit incomplete documentation for hardware scan modes; async AI support is intentionally constrained to single-channel operation despite broader hardware capability.
- `apci3xxx_ai_ns_to_timer()` appears to write `*ns = timer * time_base`, using the enum-like time-base index rather than the real unit scale; that may be a logic bug or at least a suspicious quantization result worth review.
- Reset unconditionally disables and re-enables `dev->irq`; if attach succeeded without an IRQ, that path depends on generic kernel tolerance.
- The large capability matrix means descriptor mistakes can misbuild subdevice layouts for many boards at once.

## Test/Build Signals
- The PCI table and board descriptor table are the main structural validation source; each board variant should produce the expected number and type of subdevices.
- Async AI runtime testing should focus on the documented single-channel limitation and timing quantization behavior.
- Because the driver uses both MMIO and port I/O plus optional IRQs, it is a good integration test for diverse Comedi core facilities.
