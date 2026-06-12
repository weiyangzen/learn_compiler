# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_i2c_sw.c

## Purpose
Implements software bit-banged I2C over DDC GPIO pins for DCE. It is the fallback path when the hardware I2C engine is unavailable or unsupported.

## Important APIs/data structures
- `dce_i2c_sw_construct()` stores the DC context.
- `dce_i2c_engine_acquire_sw()` opens a DDC line in fast-output GPIO mode with short retries.
- `dce_i2c_submit_command_sw()` executes all payloads and releases the DDC line.
- Internal helpers implement I2C start/stop, byte read/write, ACK/NACK, SCL clock-stretch waiting, and per-payload action conversion.

## Control flow
The engine sets a clock delay from requested kHz speed with a minimum delay. For each payload it emits a start or repeated start, writes the 7-bit address plus R/W bit, then either shifts out each data byte and checks ACK or samples each incoming byte and sends ACK/NACK depending on whether more bytes follow. A stop condition is sent after final payloads or on failure. Acquisition and release are handled around the whole command.

## Dependencies
Depends on `dce_i2c.h`, `dce_i2c_sw.h`, hardware transaction action/status definitions from the shared I2C header path, and GPIO/DDC services (`dal_ddc_open`, `dal_ddc_close`, `dal_gpio_get_value`, `dal_gpio_set_value`). Uses `udelay()` for bus timing.

## Integration points
`dce_i2c_submit_command()` creates this stack-backed engine when hardware acquisition fails. It shares `struct i2c_payload` and `struct i2c_command` semantics with the hardware backend, so EDID/DDC callers do not need a separate software path.

## Risks
Timing is CPU-delay based and can be affected by scheduling, interrupt context, or very high requested speeds. `wait_for_scl_high_sw()` divides by `clock_delay_div_4`; speed setup enforces a delay floor to avoid zero, but future changes must preserve that. The code supports repeated-start sequencing through MOT but returns only boolean status, losing precise NACK/timeout cause.

## Test/build signals
Build signal is compilation with GPIO/DDC interfaces and shared I2C enums. Runtime signals include EDID reads on systems where hardware I2C is busy/unavailable, correct handling of clock stretching, and no stuck SDA/SCL after failures. No file-local tests exist.
