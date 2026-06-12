# Research: sources/linux/drivers/media/rc/img-ir/Kconfig

## Purpose
This Kconfig fragment defines build options for the ImgTec IR decoder block found in some SoCs, including raw mode, hardware decode mode, and individual hardware protocol decoders.

## Important APIs/Data Structures
`IR_IMG` is the parent tristate and depends on `RC_CORE` plus `MIPS || COMPILE_TEST`. `IR_IMG_RAW` enables raw edge reporting. `IR_IMG_HW` enables hardware decoding and is selected by default when raw mode is not enabled. Protocol symbols include `IR_IMG_NEC`, `IR_IMG_JVC`, `IR_IMG_SONY`, `IR_IMG_SHARP`, `IR_IMG_SANYO`, `IR_IMG_RC5`, and `IR_IMG_RC6`; NEC selects `BITREVERSE`.

## Control Flow
There is no runtime control flow. Configuration chooses whether `img-ir` builds raw support, hardware support, and specific protocol decoders; the adjacent Makefile maps those symbols to object files.

## Dependencies
The fragment depends on rc-core and architecture/compile-test availability. Protocol-specific options depend on `IR_IMG_HW`.

## Integration Points
It is sourced from the main RC Kconfig under `RC_DEVICES`. The selected symbols feed `drivers/media/rc/img-ir/Makefile`, which composes `img-ir.o`.

## Risks
The `select IR_IMG_HW if !IR_IMG_RAW` relationship means configuration behavior changes if raw and hardware modes become mutually exclusive or independently selectable in future. Protocol symbols only make sense when hardware decode is compiled in.

## Test/Build Signals
Build matrix tests should cover `IR_IMG` with raw-only, hardware-only, and multiple protocol options. `COMPILE_TEST` should allow non-MIPS build coverage.
