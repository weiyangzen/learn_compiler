# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_core_special_masks.h

## Purpose
This header defines bitfield masks for the `PDMA0_CORE_SPECIAL` register space. It focuses on private memory-gateway and ECC-management fields rather than normal DMA traffic control.

## Important APIs/Data Structures
The main field groups are `GLBL_PRIV`, `MEM_GW_DATA`, `MEM_GW_REQ` with address/MID/read-write/valid fields, `MEM_NUMOF`, `MEM_ECC_SEL`, `MEM_ECC_CTL` for syndrome injection and clear, `MEM_ECC_ERR_MASK`, `MEM_ECC_GLBL_ERR_MASK`, and `MEM_ECC_ERR_STS`/`MEM_ECC_ERR_ADDR`. These masks describe a maintenance/debug interface into internal memories.

## Control Flow
The implied flow is diagnostic: select or address an internal memory, issue a memory-gateway request, read/write gateway data, configure ECC injection or clearing, then inspect error status and address fields. None of that control flow executes in the header, but the masks define it clearly.

## Dependencies
These masks assume a companion special-register address map exists elsewhere in the Gaudi2 tree, even though that address header is not part of this work item. They are conceptually downstream of `pdma0_core_regs.h` but serve a more privileged debug/maintenance role.

## Integration Points
Internal memory test, ECC fault injection, post-silicon validation, and low-level PDMA debug tooling integrate here. Mainline DMA submission code should not need these fields.

## Risks
Special-memory and ECC controls are inherently risky. Incorrect injection or stale valid bits can create artificial faults, and gateway address/MID misuse can touch the wrong internal memory. Because this is a special/debug plane, mistakes may be difficult to recover from gracefully.

## Test/Build Signals
Build signal is only that the masks preprocess correctly. Runtime validation would involve controlled ECC injection/clear tests and verified gateway reads/writes against known PDMA internal memories.
