# Research: sources/linux/sound/soc/codecs/rt5670-dsp.h

## Purpose

`rt5670-dsp.h` defines the small private DSP command interface used by the RT5670 codec driver family. It names DSP control registers, command encodings, DSP clock selections, busy/read-write/data-length bits, and the packed parameter structure used for DSP transactions.

## Important APIs and data structures

- `RT5670_DSP_CTRL1` through `RT5670_DSP_CTRL5` name the DSP control register window at `0xe0..0xe4`.
- `RT5670_DSP_CMD_*` values encode patch entry, memory write/read, register read/write, and data address high/low command forms in the command field of DSP control register 1.
- `RT5670_DSP_CLK_*` values select DSP operating clocks from 768 kHz down to 96 kHz.
- `RT5670_DSP_BUSY_MASK`, `RT5670_DSP_RW_MASK`, `RT5670_DSP_DL_*`, `RT5670_DSP_I2C_AL_16`, and `RT5670_DSP_CMD_EN` define status/control bits used to issue and monitor DSP commands.
- `struct rt5670_dsp_param` packages a DSP command format, address, data word, and command byte as `u16/u8` fields.

## Control flow

The header itself has no executable flow. It enables code that includes it to:

- Select a DSP command type by combining one of the `RT5670_DSP_CMD_*` constants with data length, access width, clock, and command-enable bits.
- Write target high/low data address selectors through the `RT5670_DSP_REG_DATHI` and `RT5670_DSP_REG_DATLO` encodings.
- Poll `RT5670_DSP_BUSY_MASK` after starting a command with `RT5670_DSP_CMD_EN`.
- Carry command metadata in `struct rt5670_dsp_param` for table-driven DSP register or memory operations.

Within the listed source subset, `rt5670.c` includes this header but does not define full DSP upload routines; the visible integration is mainly DSP path routing in DAPM and the availability of these constants for adjacent RT5670 DSP support.

## Dependencies

- The header uses kernel integer aliases `u16` and `u8`, which are available through normal Linux codec-driver include chains.
- It depends on the RT5670 hardware DSP register layout and is included by `rt5670.c` together with `rt5670.h`.
- Command constants are meaningful only when used with a regmap/component path that can access the RT5670 DSP control registers.

## Integration points

- `rt5670.c` includes this header and defines DSP-related DAPM controls and routes such as DSP upstream/downstream bypass and DSP path muxes.
- Any separate DSP patch-loader implementation for this codec would use `struct rt5670_dsp_param` and the command/control masks here to write DSP memory or registers.
- The DSP register addresses are part of the same codec regmap namespace as the rest of RT5670 register access.

## Risks

- The command values are opaque hardware encodings; a wrong constant can cause writes to the wrong DSP address or command type.
- Busy polling and command-enable sequencing are not enforced by the type system, so callers must order register writes correctly.
- The structure has no explicit packing annotation. Current fields naturally fit compactly for kernel C usage, but binary-table assumptions should be checked if arrays are serialized or shared externally.
- Since `rt5670.c` only lightly uses DSP concepts in this subset, dead or stale DSP constants could evade normal audio-path testing.

## Test and build signals

- Build coverage is simple: `rt5670.c` must include this header without duplicate or missing symbol errors.
- DSP-specific functional testing would require hardware or an implementation that issues memory/register commands and verifies `RT5670_DSP_BUSY_MASK` clears.
- Audio routing tests involving DSP bypass muxes in `rt5670.c` can catch integration breakage around DSP path naming, but not low-level DSP command correctness.
- Static checks should confirm command masks do not overlap unexpected fields in DSP control register 1.
