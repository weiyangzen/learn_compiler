# Research: sources/linux/drivers/comedi/drivers/ni_atmio16d.c

## Purpose
This driver targets legacy National Instruments AT-MIO-16 and AT-MIO-16D ISA boards. It provides analog input, analog output, simple DIO, and optional 8255-backed DIO, with limited interrupt-driven AI command support built around the on-board AM9513A timers.

## Important APIs/data structures
- `struct atmio16d_private` stores ADC/DAC mode selections from module options plus cached command-register state and AO range tables.
- `reset_counters()` and `reset_atmio16d()` program the AM9513A timer block and return the board to a predictable baseline.
- `atmio16d_ai_cmdtest()` validates a narrow trigger model.
- `atmio16d_ai_cmd()` programs mux/gain tables, sample timing, sample count, scan timing, and interrupt enable bits.
- `atmio16d_ai_insn_read()`, `atmio16d_ao_insn_write()`, `atmio16d_dio_insn_bits()`, and `atmio16d_dio_insn_config()` implement synchronous instruction paths.

## Control flow
- `atmio16d_attach()` reserves the I/O region, allocates subdevices and private state, resets hardware, optionally requests the main IRQ, consumes user configuration options into private mode fields, and wires up four subdevices.
- AI subdevice 0 supports immediate reads always and command-based acquisition only if an IRQ was acquired.
- Command execution resets counters, loads the mux-gain table from the chanlist, chooses a timer base clock from `convert_arg`, programs up to a 32-bit sample count using counters 4 and 5, optionally programs scan pacing, clears FIFO state, enables DAQ and interrupts, and starts the acquisition.
- The interrupt routine is minimal: it reads one FIFO sample, pushes it into the Comedi buffer, and signals events.
- Detach resets the board again before legacy teardown.

## Dependencies
- Uses Comedi core and optional 8255 subdevice initialization.
- Depends directly on ISA register I/O and Linux interrupt support.
- No other local source files are included.

## Integration points
- Registered as legacy driver name `atmio16`, with board variants `atmio16` and `atmio16d`.
- Option parsing drives electrical behavior directly: mux mode, ranges, DAC reference/coding, and presence of the extra 8255 block all come from configuration arguments.
- The fourth subdevice delegates to `subdev_8255_io_init()` only on the `atmio16d` variant.

## Risks
- The command path is labeled “uber-experimental” in comments and only implements a narrow subset of trigger behavior.
- The IRQ handler blindly reads one FIFO value per interrupt and does not inspect status/error bits, so throughput and fault handling are shallow.
- DMA-related configuration options are documented but not actually used in this file’s active logic.

## Test/build signals
- Build signal: standalone legacy Comedi module with two board names.
- Runtime signal: AI command support is only enabled when `request_irq()` succeeds.
- There are no self-tests; realistic confidence comes from reset succeeding, AI read timeouts behaving correctly, and AM9513A timer programming producing expected paced acquisition.
