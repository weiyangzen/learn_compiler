# Research: sources/linux/sound/pcmcia/pdaudiocf/pdaudiocf_pcm.c

## Purpose
This file exposes PDAudioCF capture as an ALSA PCM device. It defines capture hardware capabilities, PCM callbacks for open/close/prepare/trigger/pointer, SRAM draining before capture, and AK4117 control integration.

## Important APIs/Data Structures
- `snd_pdacf_pcm_new()` creates one capture-only PCM named `PDAudioCF`, installs `pdacf_pcm_capture_ops`, uses VMALLOC managed buffers, and builds AK4117 controls on the capture substream.
- `pdacf_pcm_capture_hw` advertises interleaved mmap capture, pause/resume, S16, packed S24, and S32 formats, rates from 32 kHz to 192 kHz, and one or two channels.
- `pdacf_pcm_prepare()` derives `pcm_channels`, endian/swap flags, unsigned conversion XOR, sample/frame sizing, AK4117 data format, interrupt level bits, buffer size, period size, and DMA area.
- `pdacf_pcm_trigger()` starts or stops recording by updating `PDAUDIOCF_RECORD` in `SCR` after validating AK4117 lock/rate.

## Control Flow
Open rejects stale hardware, copies static hardware constraints into runtime, stores the chip as private data, and records the active substream. Prepare drains SRAM by reading until read and write pointers match, configures FPGA and AK4117 data format for 16-bit or 24-bit paths, enables level interrupts, and caches ring buffer parameters used by the IRQ thread. Start/resume/pause-release resets software counters, checks that AK4117 is locked and matches the requested runtime rate, then sets the record bit. Stop/suspend/pause-push clears the record bit and decrements `pcm_running`. Close reinitializes hardware and clears `pcm_substream`.

## Dependencies
The file depends on ALSA PCM helpers, AK4117 helpers, PDAudioCF register accessors/macros, and core reinitialization from `pdaudiocf_core.c`. It assumes the threaded IRQ will drain captured samples according to the cached PCM format fields.

## Integration Points
The PCM object created here is the user-visible capture endpoint. `pdacf_threaded_irq()` consumes the runtime fields initialized in prepare, while `snd_pdacf_ak4117_create()` must have already created `chip->ak4117` before `snd_pdacf_pcm_new()` builds AK4117 controls. The PCMCIA driver supplies card lifetime and IRQ registration.

## Risks
`pcm_xor` is only set when the format is unsigned and is not explicitly cleared in prepare, so future format additions should ensure stale conversion state cannot leak between prepares. Rate validation relies on AK4117 external-rate reporting at trigger time; signal unlock produces `-EIO`. SRAM clear has a bounded loop and can fail with `-EIO` if hardware pointers never converge.

## Test/Build Signals
Build coverage requires ALSA PCM, PDAudioCF, and AK4117 symbols. Runtime test signals include `arecord` success for all advertised formats/rates, accurate pointer movement, expected `-EIO` on unlocked digital input, period wakeups under load, and clean close/reopen without stale capture state.
