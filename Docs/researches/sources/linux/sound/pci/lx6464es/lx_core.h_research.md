# Research: sources/linux/sound/pci/lx6464es/lx_core.h

## Purpose

`lx_core.h` declares the low-level LX6464ES hardware interface: DSP and PLX register indices, firmware message structure, DSP command helpers, pipe/stream/buffer/level APIs, interrupt entry points, and stream-format constants.

## Important APIs and Data Structures

- DSP register enum maps symbolic registers such as `eReg_CSM`, `eReg_CRM1`, `eReg_CONFES`, and MAC registers to offsets implemented in `lx_core.c`.
- PLX enum maps PCI bridge registers such as mailboxes, doorbell, interrupt control/status, and chip control.
- `struct lx_rmh` stores one firmware command and response: command length, status length/type, opcode index, and up to 12 command/status words.
- Function prototypes cover board version/clock/MAC, pipe allocation/state, stream format/state, buffer give/cancel/ask, level mute/peaks, and IRQ enable/disable.
- `unpack_pointer` splits DMA addresses into low/high 32-bit words.

## Control Flow

High-level code calls these helpers during probe, PCM prepare, trigger, interrupt servicing, and mixer/proc operations. Inline wrappers map stream start, pause, and stop to `lx_stream_set_state`.

## Dependencies

The header depends on `lx_defs.h` for firmware opcodes, states, buffer flags, and error constants, plus Linux interrupt and ALSA PCM types.

## Integration Points

`lx6464es.c` uses this header as its hardware abstraction. `lx_core.c` implements every declared helper and uses the constants to serialize commands through the MicroBlaze firmware interface.

## Risks

The register enums must match the offset tables in `lx_core.c`; reordering either side breaks MMIO access. `struct lx_rmh` has fixed 12-word command/status arrays, so command length and status length must never exceed the firmware register window.

## Test and Build Signals

Compilation validates declarations and inline helpers. Runtime signals include successful DSP version/clock/MAC reads, pipe state transitions through `PSTATE_IDLE` and `PSTATE_RUN`, and correct buffer address handling on 32-bit and 64-bit hosts.
