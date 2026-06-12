# Research: sources/linux/arch/m68k/hp300/config.c

## Purpose
Provides HP300 platform configuration and early-machine setup for Linux/m68k. It parses bootinfo records, exposes model/LED state, reads and writes the RTC, and installs HP300-specific machine hooks.

## Important APIs/Data Structures
- Global state: `hp300_model`, `hp300_uart_scode`, `hp300_ledstate`, `hp300_model_name`.
- Public entry points: `hp300_parse_bootinfo`, `config_hp300`.
- Private helpers: `hp300_pulse`, `hp300_get_model`, `hp300_rtc_read`, `hp300_rtc_write`, `hp300_hwclk`, `hp300_init_IRQ`.
- Static model string table `hp300_models[]`.
- RTC register and command macros around `RTCBASE`.

## Control Flow
- `hp300_parse_bootinfo` switches on `bi_record->tag`, recording the model and UART scode while reporting unknown tags to the caller.
- `hp300_rtc_read` and `hp300_rtc_write` serialize device access under local interrupt disable, polling the RTC busy/data-ready bits before exchanging command and data nibbles.
- `hp300_hwclk` converts RTC BCD-ish digit registers into `struct rtc_time` fields on reads and writes the inverse mapping on writes, including 24-hour mode and year wrapping.
- `config_hp300` installs machine hooks (`mach_sched_init`, `mach_hwclk`, `mach_reset`, and optionally `mach_heartbeat`), validates the detected model range, logs the chosen model, extends `hp300_model_name`, and initializes the serial console.

## Dependencies
- Linux headers for module/init/runtime support plus m68k platform headers such as `machdep.h`, `bootinfo*.h`, `hp300hw.h`, and `io.h`.
- Depends on external routines like `hp300_sched_init`, `hp300_reset`, `blinken_leds`, and `hp300_setup_serial_console`.

## Integration Points
- Main HP300 machine-registration file for Linux/m68k.
- Hands the scheduler/timer subsystem to [time.c](/home/sansha-2/Github/learn_compiler/sources/linux/arch/m68k/hp300/time.c).
- Exports LED state for other platform code and binds RTC access into the generic `mach_hwclk` hook.

## Risks
- The RTC accessors busy-wait with interrupts disabled; hardware non-responsiveness would stall the CPU.
- Model validation is hardcoded and panics on unknown IDs, which is safe but unforgiving.
- The bootinfo parser ignores UART address records locally, so later code must not assume that field was preserved here.

## Test/Build Signals
- No unit tests are present.
- Build linkage to machine hooks and console/timer helpers is required.
- Runtime signals include the boot log `Detected HP9000 model ...`, working RTC reads/writes, and successful serial-console initialization on supported models.
