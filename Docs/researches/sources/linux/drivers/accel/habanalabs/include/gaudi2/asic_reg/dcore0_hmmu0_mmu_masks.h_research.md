# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_hmmu0_mmu_masks.h

## Purpose
This header defines the bitfields for `DCORE0_HMMU0_MMU`, the main MMU control and fault-capture bank for HMMU0 in DCORE0.

## Important APIs/data structures
- Global enable/policy: `MMU_ENABLE_*`, `FORCE_ORDERING_*`, `FEATURE_ENABLE_*`, `MMU_BYPASS_*`, `STATIC_MULTI_PAGE_SIZE_*`.
- Address ordering and topology: `VA_ORDERING_MASK_*`, `LOG2_DDR_SIZE_*`, `SCRAMBLER_*`, `PIPE_CREDIT_*`, `CORE_SEP_CACHE_RNG_*`, `CORE_SEP_SLICE_CRDT_*`, `TOTAL_SLICE_CREDIT_*`.
- Fault capture: `PAGE_ERROR_CAPTURE_*`, `PAGE_ERROR_CAPTURE_VA_*`, `ACCESS_ERROR_CAPTURE_*`, `ACCESS_ERROR_CAPTURE_VA_*`, `ACCESS_PAGE_ERROR_VALID_*`.
- Interrupting and debug: `SPI_SEI_MASK_*`, `SPI_SEI_CAUSE_*`, `INTERRUPT_CLR_*`, `INTERRUPT_MASK_*`, `DBG_MEM_WRAP_RM_*`, `SPI_CAUSE_CLR_*`.
- ID tracking: `PAGE_FAULT_ID_*`, `PAGE_ACCESS_ID_*`, `MMU_SRC_NUM_*`.
- Range protection arrays: `MMU_RR_SEC_MIN/MAX_*` and `MMU_RR_PRIV_MIN/MAX_*`.
- Illegal/RAZWI capture: `ILLEGAL_ADDR_*`, `RAZWI_WRITE_*`, `RAZWI_READ_*`, `RAZWI_ADDR_*`.

## Control flow
The expected MMU programming flow is:
1. Enable the MMU and choose ordering/feature policy.
2. Configure protected or special address ranges and optional bypass behavior.
3. Run traffic and capture page/access faults through the fault and ID registers.
4. Clear/acknowledge interrupt causes and inspect RAZWI or illegal-address state during failures.

## Dependencies
- Register offsets are in `dcore0_hmmu0_mmu_regs.h`.
- Closely related to `dcore0_hmmu0_stlb_*`, which manages the shared TLB/cache side.
- Consumed by MMU bring-up and fault-handling code.

## Integration points
- Accelerator virtual-memory initialization.
- Fault handling and report generation for page/access violations.
- Security and privilege-range enforcement logic.

## Risks
- The range-protection arrays are broad and repetitive; wrong index or min/max pairing can open or block the wrong aperture.
- Bypass and ordering bits are high-impact and can change correctness, not just performance.
- Fault capture registers are usually write-to-clear or latch-once semantics; misuse can erase evidence.

## Test/build signals
- Build signal: macro-only.
- Runtime signal: MMU enablement, page-fault capture, privilege-range enforcement, and interrupt handling.
- Fault-injection and address-range tests are the meaningful validation for this header’s fields.
