# Research: sources/linux/drivers/net/ethernet/hisilicon/hns/hnae.h

## Purpose

This header defines the public HNAE framework contract between HNS acceleration engines and their consumers. It describes descriptor formats, ring and queue state, AE operation callbacks, handle metadata, buffer operation hooks, link/media enums, public registration APIs, and common bit/ring helper macros.

## Important APIs/Data Structures

- `struct hnae_desc` is the packed hardware descriptor format, with TX and RX views over the same descriptor memory.
- `struct hnae_desc_cb` stores the software side of a descriptor: DMA address, CPU buffer pointer, private object, page offset, length, reuse flag, and descriptor type.
- `struct hnae_ring` tracks descriptor memory, ring indices, interrupt state, buffer sizing, coalescing state, and per-ring statistics.
- `struct hnae_queue` pairs one TX ring with one RX ring and links them to the owning `hnae_handle`.
- `struct hnae_ae_ops` is the major provider callback table for handle allocation, start/stop/reset, IRQ toggling, link control, MAC address programming, MTU, stats, LED, register dump, and RSS operations.
- `struct hnae_ae_dev` represents a registered acceleration engine, and `struct hnae_handle` represents a consumer-visible port/VF queue set.
- Inline helpers such as `ring_dist()`, `ring_space()`, `hnae_alloc_buffer_attach()`, `hnae_replace_buffer()`, and `hnae_reinit_all_ring_desc()` provide shared ring-buffer and descriptor-buffer mechanics.

## Control Flow

- Providers fill `struct hnae_ae_ops` and register a `struct hnae_ae_dev`; consumers get a `struct hnae_handle` and operate through callbacks and ring structures.
- RX buffer setup flows through `hnae_reserve_buffer_map()`, which calls the active `hnae_buf_ops` allocator and mapper, then attaches the DMA address into the hardware descriptor.
- Buffer replacement and reuse helpers update the descriptor address and clear RX status fields before hardware reuse.
- Ring distance and space helpers maintain one unused slot between producer and consumer indices.
- Reinitialization helpers walk all queues on a handle and reset RX descriptor DMA addresses or page offsets after buffer size changes.

## Dependencies

- Kernel headers for ACPI, devices, modules, netdevices, notifiers, PHY interfaces, DMA direction, and basic types.
- Public UAPI-like constants include descriptor bit fields for HNS v1 and v2 TX/RX descriptors.
- `hnae.c` implements the declared APIs: `hnae_get_handle()`, `hnae_put_handle()`, AE registration, notifier registration, and handle reinit.
- Hardware-facing files use `hnae_set_field()`, `hnae_set_bit()`, `hnae_get_field()`, and `hnae_get_bit()` extensively for register and descriptor bit manipulation.

## Integration Points

- `hns_ae_adapt.c` implements a concrete `struct hnae_ae_ops` table for DSAF and returns handles whose flexible `qs[]` array references RCB ring pairs.
- MAC, DSAF, PPE, and RCB layers share `hnae_handle` metadata for port type, media type, PHY device, coalescing, VF id, external port id, and destination port id.
- Upper Ethernet code can call `hnae_queue_xmit()` to publish TX descriptors by writing the TX tail register.
- EtHTool-style integration is represented by callback slots for stats strings, stats values, register dumps, coalescing, RSS, loopback, and LED identification.

## Risks

- `struct hnae_desc` is a hardware ABI; field layout, endianness, and packed representation must stay exact.
- Ring helpers assume valid indices and a nonzero descriptor count. In non-debug builds, `assert()` compiles away, so callers must validate state.
- `hnae_replace_buffer()` copies a reserved descriptor control block wholesale; stale fields in the reserved block would become live state.
- Callback tables have many optional functions, so consumers must check for NULL unless a callback is documented and validated as mandatory.
- `hnae_ae_ops` mixes lifecycle, data path, diagnostics, and configuration APIs; changes to it affect provider and consumer build compatibility.

## Test/Build Signals

- Build signal: all HNS provider and consumer files must agree on the definitions in this header, especially flexible-array allocation for `struct hnae_handle`.
- Descriptor signal: RX descriptor refill should leave valid DMA addresses and cleared RX status fields after attach, replace, or reuse.
- API signal: provider registration should fail when mandatory callbacks are absent, matching the checks in `hnae.c`.
- Stats/diagnostic signal: callback counts for strings, stats, and register dumps must match the buffers filled by provider implementations.
