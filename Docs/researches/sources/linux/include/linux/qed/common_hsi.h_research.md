# Research: sources/linux/include/linux/qed/common_hsi.h

## Purpose
`common_hsi.h` is the common host/firmware interface contract for the QED device family. It defines shared constants, fixed-size layout structures, doorbell encodings, status block formats, parsing flags, register-pair helpers, and cross-protocol context fragments used by Ethernet, storage, RDMA, and LL2 code.

## Important APIs/Data Structures
- DMA/register helpers: `PTR_LO`, `PTR_HI`, `DMA_LO_LE`, `DMA_HI_LE`, `DMA_REGPAIR_LE`, `HILO_64`, and `HILO_DMA_REGPAIR` convert host addresses and firmware `struct regpair` values.
- Hardware and firmware limits: `MAX_NUM_PORTS`, `MAX_NUM_PFS`, `MAX_NUM_VFS`, `MAX_NUM_VPORTS`, queue-zone sizes, connection/task segment types, firmware version fields, GTT sizes, and DQ aggregate command selectors.
- Shared structures: `struct regpair`, `struct status_block`, `struct cau_pi_entry`, `struct cau_sb_entry`, `struct core_db_data`, `struct parsing_and_err_flags`, `struct parsing_err_flags`, `struct timers_context`, `struct rdif_task_context`, and `struct tdif_task_context`.
- Doorbell ABI: `enum db_dest`, `enum db_agg_cmd_sel`, `struct db_l2_dpm_data`, `struct db_rdma_dpm_params`, `struct db_rdma_dpm_data`, `struct db_legacy_addr`, and `struct db_pwm_addr`.
- Interrupt ABI: `enum igu_int_cmd`, `enum igu_seg_access`, and `struct igu_prod_cons_update`.

## Control Flow
This header has no runtime control flow by itself. It describes the data exchanged during driver flows: a client prepares little-endian register pairs and bit fields, writes doorbells using the encoded destinations and aggregate selectors, firmware updates queue zones/status blocks, and the host acknowledges interrupts through IGU producer/consumer updates.

## Dependencies
It includes `<linux/types.h>`, `<asm/byteorder.h>`, `<linux/bitops.h>`, and `<linux/slab.h>`. Consumers depend on Linux endian conversion, bit operations, DMA address types, and allocation-related definitions.

## Integration Points
- Included by `qed_if.h` and `qed_chain.h`, making it a base dependency for higher-level QED interfaces.
- Referenced by protocol HSI headers for shared `regpair`, status block, doorbell, parsing, and DIF/PI task context definitions.
- The `FIELD_VALUE`, `SET_FIELD`, and `GET_FIELD` style macros in `qed_if.h` are designed around the `_MASK`/`_SHIFT` constants defined here and in protocol HSI headers.

## Risks
- Layout drift is high risk: structures map hardware/firmware ABI and must not be casually reordered, resized, or converted to native-endian fields.
- Bitfield macros rely on exact `_MASK` and `_SHIFT` pairing; a wrong constant silently corrupts doorbells or context state.
- Address helper misuse can truncate or byte-swap DMA addresses incorrectly, especially across 32-bit and 64-bit builds.
- Many constants encode device-generation limits; changing one limit without matching firmware support can overrun queues or contexts.

## Test/Build Signals
- Primary signal is successful compilation of QED consumers that include this header.
- Sparse/endian warnings are useful because the header deliberately mixes CPU values with `__le16`, `__le32`, and `__le64`.
- Runtime validation comes from firmware bring-up, interrupt acknowledgements, queue doorbells, and protocol offload tests that exercise shared status and doorbell formats.
