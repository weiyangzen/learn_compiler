# Research: sources/linux/include/uapi/sound/emu10k1.h

## Purpose
This header defines the ALSA hwdep UAPI for Creative EMU10K1/Audigy FX8010 DSP programming. It exposes instruction opcodes, register maps, bus/input/output channel constants, debug register masks, DSP code upload/download structures, TRAM access, PCM routing records, and hwdep IOCTLs.

## Important APIs and Data Structures
Instruction constants include `iMAC0` through `iSKIP`, with separate operand/result/opcode masks for EMU10K1 and Audigy instruction formats. Register and route macros cover FX buses, external inputs/outputs, constants, GPRs, TRAM data/address registers, Audigy variants, and debug bits.

Data structures include `snd_emu10k1_fx8010_info`, `emu10k1_ctl_elem_id`, `snd_emu10k1_fx8010_control_gpr`, legacy `snd_emu10k1_fx8010_control_old_gpr`, `snd_emu10k1_fx8010_code`, `snd_emu10k1_fx8010_tram`, and `snd_emu10k1_fx8010_pcm_rec`. IOCTLs include info, code poke/peek, TRAM setup/poke/peek, PCM poke/peek, protocol version, stop/continue, zero TRAM counter, single step, and debug read.

## Control Flow
A hwdep client queries FX8010 info, prepares GPR initializers, optional control definitions, TRAM maps, and instruction bitmaps, then uploads or reads DSP code. Runtime control can configure TRAM memory, expose FX-backed PCM streams, stop/continue the DSP, single-step instructions, and read debug status.

## Dependencies
It conditionally includes `linux/types.h` on Linux and copies a bitmap declaration pattern for userspace compatibility. It uses userspace pointers inside ABI structs, so kernel compat code must translate pointer sizes and validate pointed buffers.

## Integration Points
This integrates with ALSA hwdep devices for SB Live!/Audigy cards, mixer controls, PCM substreams, and user DSP configuration tools. It also depends on the generic ALSA protocol-version macro and hwdep device plumbing from `asound.h` in practical use.

## Risks
The interface grants low-level DSP programming capability; invalid code or register maps can disrupt audio routing or hardware state. Pointer fields and bitmap sizes are ABI-sensitive, especially across 32-bit/64-bit compat. Audigy and EMU10K1 instruction/register formats differ, so tools must select masks and register ranges based on hardware info.

## Test and Build Signals
Tests should compile userspace tools, query `SNDRV_EMU10K1_IOCTL_INFO`, upload a minimal no-op or known-good DSP code image, peek it back, and validate TRAM/PCM record handling. Negative tests should reject invalid GPR/TRAM/instruction bitmaps and unsupported Audigy-only registers on older hardware.
