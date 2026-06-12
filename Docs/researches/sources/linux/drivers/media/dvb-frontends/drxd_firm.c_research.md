# Research: sources/linux/drivers/media/dvb-frontends/drxd_firm.c

## Purpose
Static firmware/register table source for the DRXD driver. It encodes initialization scripts, HI firmware patches, diversity scripts, reset tables, and revision-specific A2/B1 register presets consumed by the hard driver table loader.

## Important APIs/Data Structures
- Table encoding uses `WRBLOCK(address, length)` followed by little-endian 16-bit register data and terminates with `END_OF_TABLE`.
- `WR16(address, data)` is a one-word table entry helper used for patching individual registers.
- HI patch tables include `DRXD_InitAtomicRead`, `DRXD_HiI2cPatch_1`, and `DRXD_HiI2cPatch_3`.
- Initialization/reset families include `DRXD_ResetCEFR`, `DRXD_InitFEA2_1`, `DRXD_InitFEA2_2`, `DRXD_InitFEB1_1`, `DRXD_InitFEB1_2`, `DRXD_InitCPA2`, `DRXD_InitCPB1`, `DRXD_InitCEA2`, `DRXD_InitCEB1`, `DRXD_InitEQA2`, `DRXD_InitEQB1`, `DRXD_InitECA2`, `DRXD_InitECB1`, `DRXD_ResetECA2`, `DRXD_ResetECRAM`, and `DRXD_InitSC`.
- Diversity tables include `DRXD_InitDiversityFront`, `DRXD_InitDiversityEnd`, `DRXD_DisableDiversity`, `DRXD_StartDiversityFront`, `DRXD_StartDiversityEnd`, `DRXD_DiversityDelay8MHZ`, and `DRXD_DiversityDelay6MHZ`.

## Control Flow
There is no executable control flow beyond static data construction. Runtime control enters through `drxd_hard.c` `WriteTable()`, which repeatedly decodes an address, a word length, and `length * 2` bytes of payload until it sees `0xffffffff` or a zero length. Higher-level initialization functions select one of these arrays based on chip type and operating mode, then stream the encoded blocks to the demodulator over I2C.

## Dependencies
- Includes `drxd_firm.h`, which supplies exported declarations and pulls in `drxd_map_firm.h` register address macros.
- Every table depends on the register-map macro names matching the target DRX3975D-A2 or DRX397xD-B1 hardware layout.
- The hard driver depends on the little-endian table encoding matching `WriteTable()` and `WriteBlock()` expectations.

## Integration Points
- `SetDeviceTypeId()` in `drxd_hard.c` assigns these arrays into `drxd_state` table pointers according to A2/B1 revision and diversity capability.
- `DRXD_init()` applies HI patches, reset tables, FE/FT/CP/CE/EQ/EC/SC initialization tables, and microcode download in a fixed sequence.
- `DRX_Start()` reuses selected init tables while tuning a channel, and `StartDiversity()` applies diversity start/delay tables when diversity mode is active.
- `drxd_firm.h` exposes the arrays to the implementation; board drivers do not use this file directly.

## Risks
- The file has a TODO noting it should be generated from settings, so manual table edits are error-prone and hard to review semantically.
- A wrong address, length, byte order, or missing `END_OF_TABLE` can corrupt device state or cause `WriteTable()` to walk past the intended array.
- A2 and B1 tables are closely related but not interchangeable; incorrect selection can break initialization on one hardware revision while compiling cleanly.
- Diversity and I2C patch tables modify low-level processor behavior, so failures may appear as bus access, lock, or MPEG output problems rather than obvious table errors.

## Test/Build Signals
- Build signal: unresolved register macros or mismatched extern names in `drxd_firm.h` fail compilation/linking.
- Runtime signal: `DRXD_init()` or `DRX_Start()` returns an error when a table write fails through `WriteBlock()`.
- Hardware signal: successful DVB-T lock after initialization indicates that the table set, loaded microcode, and hard-driver register programming are mutually consistent.
- Negative signal: I2C write errors, failure to identify chip type, missing lock, or bad diversity behavior can all trace back to malformed or wrong-version table data.
