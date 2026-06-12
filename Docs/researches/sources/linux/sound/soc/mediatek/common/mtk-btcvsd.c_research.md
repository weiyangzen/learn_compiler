# Research: sources/linux/sound/soc/mediatek/common/mtk-btcvsd.c

## Purpose

This file implements the MediaTek ALSA BT SCO CVSD/MSBC PCM driver, moving encoded SCO packets between userspace-facing PCM buffers and Bluetooth SRAM with interrupt-driven synchronization and mixer controls.

## Important APIs and Data Structures

- `struct mtk_btcvsd_snd` stores IRQ, syscon/reg offsets, mapped BT packet/SRAM regions, locks, wait queues, TX/RX stream state, packet buffers, and band mode.
- `struct mtk_btcvsd_snd_stream` tracks stream state, packet read/write indexes, timestamps, xrun/timeout/mute flags, and BT SRAM buffer history.
- `mtk_btcvsd_snd_platform` provides PCM open/close/hw_params/hw_free/prepare/trigger/pointer/copy callbacks.
- Controls expose band, loopback, TX mute, IRQ/timeout status, and TX/RX timestamps.

## Control Flow

Probe allocates state, requests the BT interrupt, maps packet and SRAM regions, obtains infracfg regmap and offsets, initializes streams, idles them, and registers the component. Prepare moves streams to running, trigger toggles start flags, and the IRQ handler decodes packet type, copies RX packets from BT SRAM, writes TX packets to BT SRAM or loopback, clears BT interrupt bits, wakes wait queues, and reports periods. PCM copy callbacks move data between userspace iterators and circular packet buffers, waiting for BT IRQs when empty/full.

## Dependencies

The driver depends on OF compatible `mediatek,mtk-btcvsd-snd`, IRQ, two MMIO mappings, `mediatek,infracfg` syscon, `mediatek,offset` array, ASoC component APIs, wait queues, spinlocks, and BT firmware register conventions.

## Integration Points

It registers a standalone ASoC component named `mtk-btcvsd-snd` with PCM and mixer controls for Bluetooth SCO audio paths.

## Risks

Packet accounting is sensitive to underrun/overrun and interrupt latency. The driver directly dereferences mapped BT SRAM/register pointers and treats `0xdeadfeed` as BT sleep. Mute cleaning writes cached SRAM addresses, so stale address tracking is risky. `of_iomap()` mappings require explicit cleanup.

## Test and Build Signals

Runtime signals include successful IRQ registration, controls appearing in ALSA mixer, period callbacks during SCO traffic, no timeout/xrun flags, and correct NB/WB mute or loopback behavior.
