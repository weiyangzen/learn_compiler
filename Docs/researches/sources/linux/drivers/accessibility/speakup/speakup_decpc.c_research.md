# Research: sources/linux/drivers/accessibility/speakup/speakup_decpc.c

## Purpose
- Implements Speakup support for the internal DECtalk PC board using the board's native command/status/DMA-like I/O protocol instead of the generic tty or UART data path.
- It combines low-level board bring-up, command sequencing, custom buffered output, and DECtalk-specific punctuation/voice controls in a single driver.

## Important APIs/Data Structures
- Important low-level helpers are `dt_getstatus()`, `dt_sendcmd()`, `dt_waitbit()`, `dt_wait_dma()`, `dt_ctrl()`, `dt_sendchar()`, and `testkernel()`. High-level synth hooks are `synth_probe()`, `synth_immediate()`, `do_catch_up()`, `synth_flush()`, and `dtpc_release()`.
- Important state includes `dt_stat`, `dma_state`, `in_escape`, `is_flushing`, the `synth_portlist[]`, and the `synth_dec_pc` descriptor with `SF_DEC` enabled.

## Control Flow
- Probe scans known board ports, reserves an I/O region, runs `testkernel()` to verify firmware/kernel readiness, and only then marks the board alive. Runtime writes use `dt_sendchar()` after waiting for DMA and ready-to-receive status bits, while flushes issue DECtalk control commands and synchronize the DMA state machine back to a known point.
- The custom catch-up loop mirrors the DECtalk external driver's escape-aware pacing but uses the board-native send path instead of tty writes, injecting `PROCSPEECH` on punctuation/time boundaries and honoring flush requests from the core worker thread.

## Dependencies
- Depends on the core Speakup buffer/variable APIs, on direct I/O-port access, and on a precise understanding of the DECtalk PC board's status and command encoding documented by the macro block at the top of the file.
- Although `spk_serial_io_ops` is named in the synth descriptor, the actual buffered speech path is board-specific and only partially overlaps with the generic serial transport.

## Integration Points
- The driver integrates DECtalk-specific speech semantics into Speakup while bypassing most generic transport layers, making it one of the most hardware-specialized modules in this directory.
- Its `SF_DEC` flag and variable set align it with the other DECtalk-family drivers at the policy layer, even though the transport is entirely different.

## Risks
- This file has the highest hardware-coupling risk in the group: probe, flush, and output logic all depend on multiple board status bits, DMA state toggles, and control commands being interpreted exactly right.
- Its custom state machine is also hard to test without hardware, and failures can manifest as hangs, missed flush completions, or garbled speech rather than a clean error path.

## Test/Build Signals
- Runtime success is the probe log naming a valid DECtalk PC port range, followed by stable buffered output and flush behavior without repeated status timeouts.
- Build confidence comes from the board-specific macros, port accesses, and Speakup interfaces remaining internally consistent; there is little automated safety net beyond successful bring-up on real hardware.
