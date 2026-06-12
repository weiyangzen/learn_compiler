# Research: sources/linux/drivers/accessibility/speakup/serialio.h

## Purpose
- Declares the legacy serial-port metadata and timeout constants shared by Speakup's serial transport implementation and by synth drivers that rely on it.
- It is a hardware-description header rather than executable logic.

## Important APIs/Data Structures
- The main structure is `struct old_serial_port`, which carries the UART base port, baud base, IRQ, and a few legacy fields copied from old 8250 headers.
- Important macros include `SPK_SERIAL_TIMEOUT`, `SPK_XMITR_TIMEOUT`, `SPK_CTS_TIMEOUT`, the valid tty index bounds `SPK_LO_TTY`/`SPK_HI_TTY`, `NUM_DISABLE_TIMEOUTS`, `SPK_TIMEOUT`, and the helper macro `spk_serial_tx_busy()`.

## Control Flow
- The header has no runtime control flow. Its constants shape the transport behavior in `serialio.c`, especially timeout loops, tty index validation, and the transmit-busy predicate.
- Consumers compile these macros into polling loops and probe logic rather than consulting any dynamic configuration.

## Dependencies
- Depends on Linux serial core/register headers and `spk_priv.h` for surrounding Speakup declarations.
- It also assumes `speakup_info.port_tts` points at a compatible UART register block when `spk_serial_tx_busy()` is used.

## Integration Points
- Serves as the contract between the serial backend and synth drivers that need the old-style port description or the transport timeout policy.
- It is particularly relevant to drivers that share UART polling behavior but add their own probe or catch-up logic on top.

## Risks
- The file documents itself as a cut-and-paste compatibility layer, so the biggest risk is that it encodes obsolete assumptions about legacy serial hardware and quietly diverges from the rest of the kernel serial stack.
- Because the timeout values are compile-time constants, tuning or regression fixes require code changes rather than runtime adjustment.

## Test/Build Signals
- Build success mainly means the serial header dependencies still resolve and the transport code can compile the polling helpers against current UART definitions.
- Runtime confidence comes indirectly from `serialio.c` behavior: probes, transmit loops, and timeout handling all depend on the constants declared here.
