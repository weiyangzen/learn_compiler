# Research: sources/linux/drivers/mtd/nand/raw/gpmi-nand/bch-regs.h

## Purpose
This header defines the BCH hardware register offsets and bitfield helpers used by the i.MX GPMI NAND driver. It lets `gpmi-nand.c` program BCH interrupt control, data/metadata pointers, layout selection, and flash layout registers for different i.MX generations.

## Important APIs/Data Structures
- `HW_BCH_CTRL`, `HW_BCH_STATUS0`, `HW_BCH_MODE`, pointer registers, `HW_BCH_LAYOUTSELECT`, `HW_BCH_FLASH0LAYOUT0`, `HW_BCH_FLASH0LAYOUT1`, and `HW_BCH_VERSION`: register offsets.
- `BM_BCH_CTRL_COMPLETE_IRQ_EN` and `BM_BCH_CTRL_COMPLETE_IRQ`: interrupt enable/status masks.
- `BF_BCH_FLASH0LAYOUT0_*()` and `BF_BCH_FLASH0LAYOUT1_*()`: encode BCH geometry fields for block count, metadata size, ECC strength, Galois-field length, data chunk size, and page size.
- MX6-specific masks and shifts are selected through `GPMI_IS_MX6(x)`.

## Control Flow
The header has no executable control flow. Its macros are evaluated by the GPMI driver when deriving BCH layouts and writing BCH registers before ECC-assisted read/write operations.

## Dependencies
- Relies on `GPMI_IS_MX6(x)` and the driver context type from `gpmi-nand.h` being visible to macros that choose MX6 field encodings.
- Used with memory-mapped register accessors in `gpmi-nand.c`.

## Integration Points
- `gpmi_bch_layout_std()` builds `bch_flashlayout0` and `bch_flashlayout1` using these field helpers.
- `gpmi_nfc_exec_op()` writes the computed layout values to `HW_BCH_FLASH0LAYOUT0` and `HW_BCH_FLASH0LAYOUT1`.
- BCH IRQ handling uses the control register masks to enable, clear, and acknowledge completion.

## Risks
- Macros combine SoC-specific encodings with a runtime context parameter; using them before `devdata` is initialized would produce invalid layout fields.
- MX6 data-size helpers shift sizes differently than older controllers, so geometry units must match the macro expectations.
- These constants are hardware-contract definitions; incorrect values would cause ECC miscorrection or DMA/BCH hangs.

## Test/Build Signals
- Build confirms the macros compile with the GPMI driver include order.
- Hardware validation should include ECC layout programming on MX23/MX28 and MX6+ variants, BCH completion IRQ delivery, and read/write correction at several page/OOB sizes.
