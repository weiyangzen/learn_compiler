# Research: sources/linux/sound/soc/mediatek/mt8192/mt8192-reg.h

## Purpose

`mt8192-reg.h` is the register and bit-field definition header for the MT8192 audio front end. It gives the rest of the MT8192 ASoC driver symbolic names for AFE register offsets, control bit shifts, masks, masked-shift values, IRQ fields, memory-interface fields, I2S/PCM/TDM controls, ADDA/MTKAIF controls, interconnection registers, monitor registers, and the maximum valid register.

## Important APIs/Data Structures

- The `MT8192_MEMIF_PBUF_SIZE_*` enum defines supported memory-interface prefetch buffer size values.
- Each register field is generally represented by `<FIELD>_SFT`, `<FIELD>_MASK`, and `<FIELD>_MASK_SFT`, allowing callers to use `regmap_update_bits()` without open-coded constants.
- Global enable and status fields include `AFE_ON_*`, DL/UL/AWB/DAI enables in `AFE_DAC_CON0`, and `AFE_ON_RETM_*`.
- Interface groups cover I2S1-I2S9, CONNSYS I2S, PCM, TDM in/out, gain blocks, ADDA downlink/uplink, MTKAIF protocol and FIFO response fields, sine generation, sidetone, HDMI output, IRQ control, and memory-interface buffer registers.
- Offset macros at the end of the file map symbolic register names such as `AFE_DAC_CON0`, `AFE_I2S_CON*`, `AFE_ADDA_*`, `AFE_CONN*`, memory-interface base/current/end registers, secure-mask registers, and `AFE_MAX_REGISTER`.

## Control Flow

This header has no executable control flow. It shapes control flow indirectly by defining the constants used by MT8192 AFE implementation files when they enable clocks, configure stream formats, route audio interconnections, program DMA buffers, enable interrupts, select MTKAIF protocols, and read monitor/status registers.

## Dependencies

The file is self-contained apart from the include guard and standard C preprocessor use. Its consumers depend on Linux regmap-style access patterns and must supply the surrounding driver logic that interprets each field.

## Integration Points

MT8192 AFE source files include this header to program the same hardware address space consistently. It is the shared contract between DAI implementations, PCM/memif setup, clock or power sequencing that toggles AFE registers, and codec machine-driver code that touches MTKAIF/audio pad fields through the AFE regmap.

## Risks

Incorrect shifts, masks, or offsets can silently program the wrong hardware bits and are hard to catch at compile time. Several generic field names such as `INV_LRCK_*` and `I2S_ONOFF_NOT_RESET_CK_ENABLE_*` are repeated for multiple register sections, so include order and macro reuse must be intentional. The header encodes hardware revisions directly; using it with a different SoC revision or mismatched regmap range can lead to invalid register writes.

## Test/Build Signals

Build signals are compile coverage of all MT8192 AFE files that include this header and absence of duplicate macro diagnostics. Runtime signals include successful regmap initialization with `AFE_MAX_REGISTER`, working playback/capture across DL/UL memory interfaces, valid IRQ counting with `AFE_IRQ_STATUS_BITS` and `AFE_IRQ_CNT_*`, correct I2S/PCM/TDM format programming, and successful ADDA/MTKAIF bring-up without register access faults.
