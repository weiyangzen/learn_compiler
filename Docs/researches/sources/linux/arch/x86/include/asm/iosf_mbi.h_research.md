# Research: sources/linux/arch/x86/include/asm/iosf_mbi.h

## Purpose
Defines IOSF sideband/MBI register constants and declares the API for reading, writing, modifying, and serializing accesses to Intel IOSF sideband ports and the P-Unit/PMIC bus.

## Important APIs/Data Structures
- Exported or inline routines: `iosf_mbi_available`, `iosf_mbi_read`, `iosf_mbi_write`, `iosf_mbi_modify`, `iosf_mbi_punit_acquire`, `iosf_mbi_punit_release`, `iosf_mbi_block_punit_i2c_access`, `iosf_mbi_unblock_punit_i2c_access`, `iosf_mbi_register_pmic_bus_access_notifier`, `iosf_mbi_assert_punit_acquired`
- Key data structures: structs `notifier_block`.
- Important macros/constants: `IOSF_MBI_SYMS_H`, `MBI_MCR_OFFSET`, `MBI_MDR_OFFSET`, `MBI_MCRX_OFFSET`, `MBI_RD_MASK`, `MBI_WR_MASK`, `MBI_MASK_HI`, `MBI_MASK_LO`, `MBI_ENABLE`, `MBI_MMIO_READ`, `MBI_MMIO_WRITE`, `MBI_CFG_READ` (plus 25 more in the file)

## Control Flow
Clients probe availability, issue read/write/modify transactions on a selected port and opcode, and optionally acquire the P-Unit path or register PMIC bus access notifiers around sensitive operations.

## Dependencies
- Direct includes: `<linux/notifier.h>`.
- Build signal from the file itself: approximately 246 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Used by Intel SoC platform drivers that need sideband register access or must coordinate PMIC and P-Unit transactions.

## Risks
MBI/IOSF access crosses subsystem boundaries and often touches firmware-owned blocks. Serialization mistakes or wrong port/opcode choices can destabilize platform hardware.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
