# Research: sources/linux/drivers/staging/rtl8723bs/include/basic_types.h

## Purpose
This header provides small Realtek compatibility definitions for success/failure values, pointer-sized types, endian conversion helpers, bitfield extraction/set macros for little-endian packet/register data, alignment helpers, and generic flag operations.

## Important APIs and Data Structures
Important definitions include `SUCCESS`, `FAIL`, `SIZE_PTR`, `SSIZE_PTR`, `EF1BYTE`, `EF2BYTE`, `EF4BYTE`, `BIT_LEN_MASK_*`, `BIT_OFFSET_LEN_MASK_*`, `LE_P*BYTE_TO_HOST_*BYTE`, `LE_BITS_TO_*BYTE`, `LE_BITS_CLEARED_TO_*BYTE`, `SET_BITS_TO_LE_*BYTE`, `N_BYTE_ALIGMENT()`, `TEST_FLAG()`, `SET_FLAG()`, `CLEAR_FLAG()`, `CLEAR_FLAGS()`, and `TEST_FLAGS()`. No structs are defined.

## Control Flow
The header has macro-only control flow. Read macros convert little-endian byte sequences to host-endian integers, shift by bit offset, and mask the requested width. Set macros clear a target field in a little-endian object and OR in the masked new value. Alignment rounds a value up to the requested byte multiple.

## Dependencies
The header includes Linux `<linux/types.h>` and `<linux/stddef.h>` and uses `le16_to_cpu()`/`le32_to_cpu()` conversions expected from the kernel type/endian environment. It is included by `drv_types.h`, so most listed HAL sources inherit these helpers.

## Integration Points
`rtl8723b_hal_init.c` uses `LE_BITS_TO_1BYTE()` for C2H TX report bit extraction. `rtl8723bs_recv.c` uses `N_BYTE_ALIGMENT()` to align receive-buffer storage. Descriptor and packet code throughout the driver relies on these little-endian bit helpers indirectly through included headers.

## Risks
The `SET_BITS_TO_LE_*` macros write through casted integer pointers and can be alignment-sensitive. The bit-length mask macros assume nonzero bit lengths no larger than the container width; invalid arguments can shift by the word size or more. `N_BYTE_ALIGMENT` preserves the historical misspelling and performs arithmetic that can overflow for very large values.

## Test and Build Signals
Build signals include no endian-helper type errors and successful use from driver headers. Runtime signals include correct C2H bit parsing, aligned receive buffer bases, and correct descriptor field encoding wherever these macros are used by included descriptor definitions.
