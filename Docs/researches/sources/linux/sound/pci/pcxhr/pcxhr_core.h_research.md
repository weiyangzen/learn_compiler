# Research: sources/linux/sound/pci/pcxhr/pcxhr_core.h

## Purpose

This header declares the low-level PCXHR DSP, firmware, RMH command, IO register, codec, pipe, and interrupt interfaces shared by the PCXHR implementation files. It is the public contract for `pcxhr_core.c`.

## Important APIs/Data Structures

- Firmware stage functions reset Xilinx/DSP logic, enable DSP interrupts, and load Xilinx, EEPROM, boot, and main DSP firmware blobs.
- `struct pcxhr_rmh` is the request/message header containing command length, status length/type, command index, command words, and status words.
- The `CMD_*` enum assigns indexes for firmware, IO, clock, pipe, stream, buffer, format, level, time-code, and signal-management DSP messages.
- Macros define DSP word masks, stream masks, command field size, `DSP_EXT_CMD_SET()`, IO register numbers, status register selectors/results, codec SPI command constants, and chip-select encodings.
- Exported APIs include `pcxhr_init_rmh()`, `pcxhr_set_pipe_cmd_params()`, `pcxhr_send_msg()`, `pcxhr_set_pipe_state()`, `pcxhr_write_io_num_reg_cont()`, `pcxhr_interrupt()`, and `pcxhr_threaded_irq()`.

## Control Flow

The header has no executable flow. It defines the command vocabulary that callers use by initializing an RMH command, optionally adding pipe or IO parameters, then sending it through the serialized core transport. It also defines the interrupt entry points registered by the PCI probe path.

## Dependencies

It forward-declares `struct firmware` and `struct pcxhr_mgr`. Most users include `pcxhr.h` before this header to provide manager and clock-type definitions needed by some declarations and macros.

## Integration Points

`pcxhr.c` uses clock/status definitions and pipe/IRQ prototypes. `pcxhr_hwdep.c` uses firmware stage calls and pipe allocation commands. `pcxhr_mixer.c` uses IO and codec constants for analog/digital level, source, and IEC958 control. `pcxhr_mix22.c` uses the clock type enum through the broader PCXHR header relationship.

## Risks

The command enum order must stay aligned with `pcxhr_dsp_cmds[]` in `pcxhr_core.c`. IO register and codec constants are magic protocol values; incorrect edits can program hardware registers destructively. `DSP_EXT_CMD_SET()` changes command layouts based on DSP version, so callers must handle old and new firmware consistently.

## Test/Build Signals

Compile-time use across all PCXHR objects validates prototype and enum consistency. Runtime validation is indirect: firmware loading, mixer controls, clock switching, PCM stream start/stop, and IRQ handling all depend on these definitions matching the DSP protocol.
