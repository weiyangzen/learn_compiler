# Research: sources/linux/arch/s390/include/asm/sclp.h

## Purpose

Defines service-call logical processor data structures and early/normal SCLP interfaces for console, topology, and firmware discovery.

## Important APIs/Data Structures

- Primary data structures: `struct sclp_chp_info`, `struct sclp_ipl_info`, `struct sclp_core_entry`, `struct sclp_core_info`, `struct sclp_info`, `struct sccb_header`, ....
- Key macros/constants: `_ASM_S390_SCLP_H`, `SCLP_CHP_INFO_MASK_SIZE`, `EARLY_SCCB_SIZE`, `SCLP_MAX_CORES`, `EXT_SCCB_READ_SCP`, `EXT_SCCB_READ_CPU`, `SCLP_ERRNOTIFY_AQ_RESET`, `SCLP_ERRNOTIFY_AQ_REPAIR`, ....
- Callable helpers or declarations: `sclp_early_adjust_va`, `sclp_early_set_buffer`, `sclp_early_read_info`, `sclp_early_read_storage_info`, `sclp_early_get_core_info`, `sclp_early_get_ipl_info`, ....
- Direct dependencies pulled into the interface: `<linux/types.h>`, `<linux/uio.h>`, `<asm/chpid.h>`, `<asm/cpu.h>`.

## Control Flow

Runtime behavior is concentrated in inline helpers declared here. Those helpers read existing task/CPU state, apply arch-specific checks or transformations, and hand a compact result back to their callers; any heavier orchestration happens in the C files that include this header.

## Dependencies

It directly depends on `<linux/types.h>`, `<linux/uio.h>`, `<asm/chpid.h>`, `<asm/cpu.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros.

## Integration Points

The header sits in the s390 channel-I/O ecosystem. It is consumed by code that talks to subchannels, channel paths, DASD or console-style devices, and its layouts must match the hardware and ioctl protocols exactly.

## Risks

Packed structs and bitfields make layout drift a primary risk; even small source edits can silently change hardware-visible or ABI-visible offsets.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. Extern declarations imply that link-time failures or missing definitions in the owning subsystem are useful secondary signals. The source itself is 203 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
