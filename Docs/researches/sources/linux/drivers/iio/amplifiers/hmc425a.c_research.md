# Research: sources/linux/drivers/iio/amplifiers/hmc425a.c

## Purpose
This platform IIO driver supports GPIO-controlled gain amplifiers/attenuators: HMC425A, HMC540S, ADRF5740, and LTC6373. It exposes hardware gain as an IIO output voltage attribute and, for LTC6373, a separate powerdown ext-info attribute.

## Important APIs/data structures
`struct hmc425a_chip_info` describes each variant: channel table, GPIO count, gain range, default code, powerdown code, and gain/code conversion callbacks. `struct hmc425a_state` stores the mutex, chip info, GPIO array, current code, and powerdown state. Variant-specific `*_gain_dB_to_code()` and `*_code_to_gain_dB()` functions encode device GPIO truth tables.

## Control flow
Probe obtains match data, sets IIO channels/name/default gain, acquires the `ctrl` GPIO array, validates GPIO count, enables `vcc-supply`, initializes locking, and writes either the default gain or the LTC6373 powerdown code. Raw writes convert `IIO_VAL_INT_PLUS_MICRO_DB` input into a GPIO code, reject out-of-range gains and writes while powered down, cache the code, and call `hmc425a_write()`. Reads convert the cached code back to gain unless powerdown is active.

## Dependencies
The driver depends on firmware match data, GPIO descriptor arrays, regulator enable, IIO sysfs/ext-info helpers, math/bit helpers, and platform driver registration. It has no regmap, IRQ, buffer, or PM handling.

## Integration points
OF compatibles `adi,hmc425a`, `adi,hmc540s`, `adi,adrf5740`, and `adi,ltc6373` select chip-info entries. Userspace controls hardware gain through IIO; LTC6373 also exposes `powerdown`.

## Risks
GPIO bit ordering and inverted code handling are device-specific and easy to regress. LTC6373 blocks gain read/write while powered down, which userspace must handle. Some conversion routines use absolute gain and integer millidecibel arithmetic, so rounding near bounds matters.

## Test/build signals
Build requires GPIO, regulator, platform, and IIO. Runtime signals include GPIO count validation, correct default code writes per compatible, gain round-trips for each variant, LTC6373 powerdown toggling, and rejection of out-of-range or powered-down gain writes.
