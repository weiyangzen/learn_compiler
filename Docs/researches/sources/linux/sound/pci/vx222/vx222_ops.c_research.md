# Research: sources/linux/sound/pci/vx222/vx222_ops.c

## Purpose

`vx222_ops.c` implements the VX222 board-specific low-level operations consumed by the shared Digigram VX core. It maps VX core registers onto VX222 I/O ports, controls DSP/Xilinx/codec reset and firmware loading, handles pseudo-DMA data movement, acknowledges IRQs, switches audio and clock sources, and adds VX222 Mic input controls.

## Important APIs and Data Structures

- `vx2_reg_offset[]` and `vx2_reg_index[]` translate VX core register IDs into per-port offsets on the DSP or PLX I/O regions.
- `vx2_inb()`, `vx2_outb()`, `vx2_inl()`, and `vx2_outl()` are the board-specific register accessors used directly and exported through operation tables.
- Firmware/loading helpers include `vx2_load_xilinx_binary()`, `put_xilinx_data()`, and `vx2_load_dsp()`.
- Runtime operation helpers include `vx2_test_and_ack()`, `vx2_validate_irq()`, `vx2_dma_write()`, `vx2_dma_read()`, `vx2_reset_dsp()`, `vx2_reset_codec()`, `vx2_change_audio_source()`, `vx2_set_clock_source()`, and `vx2_reset_board()`.
- VX222 Mic controls are implemented by `vx_input_level_*`, `vx_mic_level_*`, `vx2_set_input_level()`, and `vx2_add_mic_controls()`.
- `vx222_ops` and `vx222_old_ops` are the exported `struct snd_vx_ops` tables.

## Control Flow

The shared VX core calls the operation table selected during PCI probe. Firmware setup calls `load_dsp` with staged indices: index 1 serializes the Xilinx image through PLX GPIO/control bits and tests the load, index 2 boots the DSP, and index 3 loads the final DSP image. Board reset initializes cached CDSP/CFG state; DSP and codec reset functions then drive the corresponding hardware reset bits and, for new boards, program AKM codec defaults.

During audio streaming, the VX core calls `dma_write` or `dma_read` to move 32-bit words through the pseudo-DMA register. These routines arm pseudo-DMA direction, handle buffer wraparound based on `pipe->hw_ptr`, transfer words with `inl()`/`outl()`, update the hardware pointer, and release pseudo-DMA mode.

Interrupt handling calls `test_and_ack`, which ignores interrupts before Xilinx load, checks the memory IRQ status bit, and acknowledges by toggling the status register. `validate_irq` enables or disables both the PLX PCI interrupt mask and the board CDSP valid-IRQ bit.

Mixer/control flow for VX222 Mic initializes muted input/mic levels, adds ALSA capture volume controls, validates user values, serializes updates under the VX mixer mutex, computes Mic preamp and level words, and shifts them into the codec/programming path.

## Dependencies

The file depends on Linux I/O port access, firmware loading, mutexes, delays, rescheduling, and ALSA control/TLV support. It depends heavily on the shared VX core types and callbacks from `<sound/vx_core.h>` through `vx222.h`. Hardware dependencies include PLX9030/9050 control registers, Xilinx programming lines, VX DSP mailbox/status registers, AKM codec command format, and VX222 Mic selector semantics.

## Integration Points

The exported operation tables are consumed by `snd_vx_create()` in `vx222.c`. The functions integrate with shared VX firmware loading, IRQ handling, PCM pseudo-DMA, mixer mutex locking, and ALSA control registration. New boards use `vx222_ops`; old boards use `vx222_old_ops`, which substitutes old codec bit-writing and omits Mic control addition.

## Risks

Firmware loading is timing-sensitive and relies on bit-serial GPIO writes plus post-load status tests. Pseudo-DMA assumes byte counts are 32-bit aligned and that buffer wrap accounting matches the VX pipe state. IRQ acknowledgement must only run after Xilinx load and must preserve the required status toggle timing. AKM gain and Mic preamp calculations must stay within table/range limits. Old and new board paths share many helpers but differ in PLX register use and codec programming, increasing variant regression risk.

## Test and Build Signals

Build signals include no unresolved `vx222_ops`/`vx222_old_ops` references and successful compilation with VX core headers. Runtime signals include successful Xilinx/DSP firmware stages, passing Xilinx self-test, valid shared IRQ acknowledgement, nonblank PCM transfer through pseudo-DMA, functional source/clock switching, correct AKM volume programming, and VX222 Mic capture/mic controls appearing only on Mic hardware.
