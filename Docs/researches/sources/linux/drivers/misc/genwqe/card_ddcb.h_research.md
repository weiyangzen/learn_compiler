# Research: sources/linux/drivers/misc/genwqe/card_ddcb.h

## Purpose
Defines the GenWQE hardware DDCB and scatter-gather descriptor layouts used by the queue implementation. This file is the contract between software queue code and the accelerator service layer.

## Important APIs/Data Structures
`struct ddcb` is a packed, big-endian hardware descriptor containing interlock fields, command metadata, ASIV/ATS input variants, ASV output, CRCs, timestamps, return codes, byte counts, and a private driver field. `struct sg_entry` describes GenWQE scatter-gather entries. Constants define ASIV/ASV lengths, CRC lengths, `DDCB_SHI_*`, `DDCB_HSI_*`, big-endian interlock masks, descriptor preamble, and `SG_CHAINED`, `SG_DATA`, `SG_END_LIST` flags.

## Control Flow
This header has no executable control flow. Its layout drives `card_ddcb.c` when constructing queue entries and `card_utils.c` when constructing SGLs. The unioned ASIV region allows old service layers without ATS and newer ATS-capable descriptors to share one descriptor definition.

## Dependencies
Includes Linux integer types, byteorder helpers, `genwqe_driver.h`, and `card_base.h`. Consumers rely on the packed layout and endian annotations matching hardware exactly.

## Integration Points
Included by GenWQE queue, char-device, sysfs, debugfs, and utility modules. User-facing DDCB commands from `linux/genwqe/genwqe_card.h` are translated into this hardware format before execution.

## Risks
Any field reordering, padding, or endian mistake breaks hardware communication. The interlock word is accessed as 32 bits because some platforms lack 16-bit compare-and-swap support. The obsolete and ATS ASIV layouts overlap by design, so call sites must pick the correct copy path from the SLU ID.

## Test/Build Signals
Compile-time packing and endian types provide limited checking. Runtime validation comes from successful DDCB execution, vCRC/iCRC acceptance by hardware, correct queue progression, and meaningful debugfs DDCB dumps.
