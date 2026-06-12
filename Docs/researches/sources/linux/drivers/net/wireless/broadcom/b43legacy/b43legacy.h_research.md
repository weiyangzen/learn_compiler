# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/b43legacy.h

## Purpose
`b43legacy.h` is the central private header for the b43legacy driver. It defines hardware register offsets, SHM addresses, IRQ masks, rate constants, firmware formats, PHY/DMA/PIO/key/device state structures, locking expectations, lightweight MMIO helpers, and logging prototypes.

## Important APIs and Data Structures
- Hardware constants cover MMIO, DMA, PIO, PHY, radio, MAC control, MAC command, SSB core registers, host flags, and generic IRQ reasons.
- `struct b43legacy_phy` stores PHY/radio versioning, calibration, TSSI/NRSSI, interference, oscillator, channel, antenna, and TX-power state.
- `struct b43legacy_dma` and `struct b43legacy_pio` hold transfer backend ring/queue pointers.
- `struct b43legacy_wl` is the mac80211-level shared device container with locks, vif state, queues, work items, stats, beacon state, RNG, and device list.
- `struct b43legacy_wldev` represents one SSB 802.11 core and owns PHY, DMA/PIO, IRQ, firmware, key, LED, periodic work, and debugfs state.
- `struct b43legacy_firmware`, `struct b43legacy_fw_header`, and `struct b43legacy_iv` define firmware metadata and init-value file records.

## Control Flow
The header provides inline dispatch helpers rather than full algorithms. `b43legacy_using_pio()` is compiled differently depending on whether DMA, PIO, or both are configured. `b43legacy_status()` and `b43legacy_set_status()` wrap the atomic init-state field with a write barrier. MMIO helpers route reads/writes through SSB accessors. `b43legacy_get_lopair()` computes the local oscillator table slot for radio/baseband attenuation.

## Dependencies
The header depends on Linux kernel core, networking, PCI, SSB, mac80211, completion, hwrng, and local headers `debugfs.h`, `leds.h`, `rfkill.h`, and `phy.h`. Many constants are consumed by `main.c`, `dma.c`, `xmit.c`, `radio.c`, and `phy.c`.

## Integration Points
All listed b43legacy C files include or indirectly rely on this header. It anchors mac80211 private data (`hw_to_b43legacy_wl()`), SSB device data (`dev_to_b43legacy_wldev()`), device mode checks, register I/O, logging, and shared state ownership between interrupt, workqueue, TX, RX, firmware, LED, DMA, PIO, and debugfs paths.

## Risks
The header mixes hardware ABI constants with driver state contracts; incorrect edits can break many subsystems at once. Locking rules are documented here and are critical because IRQ, tasklet, TX work, and mac80211 callbacks share state. MMIO/SHM offsets are hardware-specific. Conditional PIO/DMA helpers must stay consistent with Kconfig and Makefile object inclusion.

## Test/Build Signals
Build coverage should include all b43legacy feature combinations because this header changes compiled structure shapes and inline helpers. Runtime signals include successful SSB probing, correct PHY/radio identification, clean init-state transitions, working TX/RX transfer selection, and no lockdep reports around `wl->mutex` and `wl->irq_lock`.
