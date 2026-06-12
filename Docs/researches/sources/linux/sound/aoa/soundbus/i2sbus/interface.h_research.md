# Research: sources/linux/sound/aoa/soundbus/i2sbus/interface.h

## Purpose
`interface.h` defines the memory-mapped I2S interface register layout and bit encodings used by the Apple AOA I2S bus driver to program clocks, serial format, data word sizes, interrupts, codec-message registers, and frame counters.

## Important APIs/Data Structures
- `struct i2s_interface_regs` models the register block with little-endian registers and padding to documented offsets.
- Interrupt bits include enable and pending flags for frame count, messages, peak, clocks stopped, sync, sample-rate, and status events.
- Serial-format macros encode clock source, MCLK divisor, SCLK divisor, master/slave mode, and wire format.
- `i2s_sf_mclkdiv()` and `i2s_sf_sclkdiv()` translate requested divisors into hardware register bits while rejecting unsupported encodings.
- Clock constants define the known source rates: 18.432 MHz, 45.1584 MHz, and 49.152 MHz.
- Data-word-size macros encode input/output channel counts and 16-bit or 24-bit transfer widths.

## Control Flow
The inline divisor helpers are the executable part. They accept a divisor and an output register accumulator, handle special encodings for selected divisors, reject odd divisors where unsupported, and add generic even-divisor encodings otherwise. `pcm.c` combines these helpers with rate and bus-factor checks before writing `serial_format` and `data_word_sizes`.

## Dependencies
- Linux fixed-width integer types and endian annotations through the including kernel headers.
- `pcm.c` depends on the macros to generate hardware-valid transport settings.
- `core.c` checks that mapped I2S MMIO is at least `sizeof(struct i2s_interface_regs)`.

## Integration Points
- `I2S_PENDING_CLOCKS_STOPPED` is used during clock reprogramming to wait for a clean stop.
- `I2S_SF_SERIAL_FORMAT_I2S_32X` and `I2S_SF_SERIAL_FORMAT_I2S_64X` match codec `bus_factor` choices.
- `I2S_DWS_*` values are programmed according to ALSA format selection.

## Risks
- The comment notes several unknown or poorly understood fields; misuse could affect unsupported hardware variants.
- `I2S_SF_EXT_SAMPLE_FREQ_INT_MASK` references `I2S_SF_SAMPLE_FREQ_INT_SHIFT`, which is not defined in this header and appears suspicious.
- Divisor encoding is hardware-specific and silently rejects some special-case collisions.

## Test/Build Signals
- Compile coverage comes from the I2S PCM code using these macros.
- Runtime validation is successful prepare at supported rates and stable clock-stop/restart during format changes.
- Unsupported rate/clock combinations should fail prepare/open rather than writing invalid serial-format values.
