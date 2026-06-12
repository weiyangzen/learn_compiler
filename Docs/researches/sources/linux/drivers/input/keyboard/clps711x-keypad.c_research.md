# Research: sources/linux/drivers/input/keyboard/clps711x-keypad.c

## Purpose
This driver scans Cirrus Logic CLPS711X/EP7209 keypad hardware using a syscon register to select columns and GPIOs to read rows. It is a polled matrix keypad driver for an 8-column matrix with a board-defined row count.

## Important APIs/Data Structures
- `struct clps711x_keypad_data`: syscon regmap, row count, row shift, and per-row GPIO state.
- `struct clps711x_gpio_data`: row GPIO descriptor and last-state bitmap for all 8 columns.
- `clps711x_keypad_poll()`: selects each column through `SYSCON1_KBDSCAN`, reads each row twice for stability, reports changed matrix codes, and clears column drive.

## Control Flow
Probe looks up the `syscon` phandle, counts and requests `row` GPIOs, reads required `poll-interval`, allocates an input device, builds a keymap for `row_count x 8`, enables MSC_SCAN and optional EV_REP, drives all columns low, installs the input poll callback, sets the poll interval, and registers the input device.

During polling, the driver asserts one column, reads each row until two consecutive values match, compares against `last_state`, emits MSC_SCAN on presses, reports mapped key state changes, then deasserts all columns before scanning the next column.

## Dependencies
- OF compatible `cirrus,ep7209-keypad`.
- Syscon/regmap access to CLPS711X `SYSCON_OFFSET` and `SYSCON1_KBDSCAN` bits.
- GPIO descriptors, input polling, and matrix-keypad helpers.

## Integration Points
- Registers platform driver `clps711x-keypad`.
- Uses firmware `row` GPIOs and matrix keymap properties to create a host-bus input device.

## Risks
- The polling loop can spin until two row reads agree; unstable GPIO input may increase latency.
- Row count must be present and positive, and columns are fixed at 8.
- Register update errors in the poll path are not checked, so syscon write failures would silently break scanning.

## Test/Build Signals
- Build requires CLPS711X MFD/syscon headers, regmap, GPIO, input polling, and matrix-keypad support.
- Runtime validation should check column selection on the syscon register, stable row reads, correct MSC_SCAN codes, and clean release reporting.
