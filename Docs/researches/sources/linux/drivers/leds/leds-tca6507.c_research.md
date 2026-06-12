# Research: sources/linux/drivers/leds/leds-tca6507.c

## Purpose
This I2C driver supports the TI TCA6507 seven-output LED/GPO controller. It provides LED brightness, hardware blink when possible, software blink fallback through LED core error signaling, and optional GPIO outputs.

## Important APIs/Data Structures
`struct tca6507_chip` maintains a shadow register file, dirty-register bitmap, three brightness/timing banks, work item, spinlock, I2C client, per-LED state, and optional `gpio_chip`. Each `struct tca6507_led` tracks assigned bank, blink timing, defaults, and class device. Timing conversion uses the `time_codes[]` table and `choose_times()`.

## Control Flow
Probe parses firmware child nodes into platform data, allocates chip state, registers LED class devices for non-GPIO entries, registers optional GPIOs, and schedules an initial register reset. Brightness changes clear blink times, release any previous bank allocation, assign a suitable brightness bank or full-on/off source, and schedule I2C writes. Blink changes normalize/default delays, attempts to allocate one of two timing banks, updates returned delays, or returns `-EINVAL` after falling back to off. Workqueue `tca6507_work()` writes dirty shadow registers over I2C.

## Dependencies
The file depends on I2C, LED class, firmware property APIs, workqueues, spinlocks, and optionally GPIOLIB. It matches `ti,tca6507`.

## Integration Points
DT children define output numbers, names, default triggers, and whether a line is GPIO via compatible `gpio`. LED core blink callbacks receive adjusted timing values. Optional GPIO integration exposes selected outputs as output-only GPIOs with inverted high/floating semantics.

## Risks
Hardware has only three intensity banks and two blink engines, so requested brightness/timing may be approximated or rejected. Shadow register writes are asynchronous; callers do not see I2C write errors from scheduled work. The firmware parser requires at least one child and allocates a seven-entry table even when fewer outputs are used. GPIO and LED use are mutually determined by child flags and can be misconfigured.

## Test/Build Signals
Build with I2C and optionally GPIOLIB. Runtime tests should cover steady brightness levels, full-on/off, blink timing acceptance/rejection around the 12.5 percent tolerance, shared bank behavior across LEDs, GPIO output mode, and work cancellation on remove.
