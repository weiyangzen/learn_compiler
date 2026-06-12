# Research: sources/linux/sound/drivers/mtpav.c

## Purpose
`mtpav.c` is an ALSA raw MIDI driver for the MOTU MIDI Timepiece AV parallel-port interface. It exposes multiple input/output rawmidi substreams for direct hardware ports, remote/network ports, the computer port, ADAT, and broadcast routing.

## Important APIs/data structures
- `struct mtpav` owns the ALSA card, I/O base, IRQ, rawmidi device, timer, spinlock, selected input/output hardware ports, and `ports[]`.
- `struct mtpav_port` tracks a rawmidi substream pair, translated hardware port, open/trigger mode bits, and MIDI running status.
- Module parameters are `index`, `id`, `port`, `irq`, and `hwports`.
- `translate_subdevice_to_hwport()` and `translate_hwport_to_subdevice()` define the mapping between ALSA substream numbers and MTPAV protocol port selectors.
- `snd_mtpav_get_RAWMIDI()` creates the duplex rawmidi device and installs input/output operations.

## Control flow
Module init registers a platform driver and a synthetic platform device. Probe allocates the ALSA card, initializes locking and timer state, creates rawmidi substreams, requests the parallel I/O region and IRQ, scans hardware ports into smart routing mode, and registers the card. Output open/close only record substream state; output trigger writes immediately and uses a jiffies timer to continue draining active substreams. Input open enables parallel-port interrupts when the first input opens; the IRQ handler reads 2-bit chunks from the status register, reconstructs MIDI bytes, handles MTP port-change messages, and forwards bytes to the active input substream.

## Dependencies
The driver depends on ALSA core/rawmidi, Linux platform devices, ISA-style I/O port helpers (`inb`, `outb`), IRQ registration, timers, spinlocks, and module parameters. It does not use the generic parport framework; it claims a fixed three-byte region directly.

## Integration points
The user-visible integration is an ALSA rawmidi card named `MTP AV MIDI`. The kernel integration is via platform-driver probe/remove lifetime and devm-managed I/O/IRQ resources. MIDI routing integrates with MTPAV's protocol by emitting `0xf5` port-selection commands and maintaining per-port running status.

## Risks
Output timer reference accounting is fragile: the `up` path checks `MTPAV_MODE_OUTPUT_TRIGGERED` before setting it, which appears inverted and could prevent timer startup for a newly triggered port. The `down` path decrements `istimer` without checking whether the port was previously triggered, which can underflow. Hardware waits are bounded but silently continue on timeout. Port naming/mapping has suspicious comparisons for ADAT and remote ranges when `hwports` differs from 8.

## Test/build signals
Build coverage comes from compiling the ALSA driver with the relevant MTPAV config enabled. Runtime signals are card registration logs, successful I/O region and IRQ claims, visible duplex rawmidi substreams, interrupt-driven MIDI input, and sustained output without timer-accounting warnings or stalls.
