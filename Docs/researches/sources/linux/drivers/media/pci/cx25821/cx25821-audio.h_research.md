# Research: sources/linux/drivers/media/pci/cx25821/cx25821-audio.h

## Purpose
Defines audio RISC/DMA sizing constants for cx25821 audio buffer programs.

## Important APIs/data structures
- `LINES_PER_BUFFER`, `AUDIO_LINE_SIZE`, and `NUMBER_OF_PROGRAMS` describe the audio buffer program layout.
- `RISC_*_INSTRUCTION_SIZE` constants encode byte sizes for RISC instruction forms.
- `MAX_BUFFER_PROGRAM_SIZE` is selected based on `USE_RISC_NOOP`.
- `MAX_AUDIO_DMA_BUFFER_SIZE` combines per-buffer program space with a sync instruction.

## Control flow
This header has preprocessor-only control flow. When `USE_RISC_NOOP` is defined, the max program size reserves space for four NOOP instructions; otherwise it reserves space for write-control instructions.

## Dependencies
No external runtime dependencies. The constants are intended to match the RISC instruction encoding used elsewhere in the cx25821 driver.

## Integration points
The constants can be used by audio DMA setup code to size coherent RISC program memory and avoid under-allocation. In the listed audio implementation, related RISC generation is done through core helpers.

## Risks
If instruction sizes or program layout assumptions drift from the hardware RISC encoding, DMA program buffers may be under- or over-sized. The header has no compile-time assertions tying these sizes to generated programs.

## Test/build signals
Compilation validates macro syntax. Runtime confidence comes from successful audio RISC program allocation and absence of audio opcode errors under capture.
