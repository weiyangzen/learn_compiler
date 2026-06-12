# Research: sources/linux/include/linux/amba/pl08x.h

## Purpose
This header defines the platform contract for the ARM PrimeCell PL08x DMA controller driver. It lets board/platform code describe slave DMA signal routing, bus reachability, memcpy defaults, and optional platform callbacks used when physical DMA request lines are multiplexed.

## Important APIs and Data Structures
`struct pl08x_channel_data` describes one logical slave channel with a `bus_id`, signal range, mux value, peripheral FIFO address, single-transfer flag, and accessible AHB bus mask. `struct pl08x_platform_data` aggregates the channel table, memcpy burst and bus-width defaults, cache/buffer protection flags, mux acquire/release callbacks, LLI and memory bus masks, and an optional `dma_slave_map`. The `PL08X_AHB1` and `PL08X_AHB2` masks select controller bus ports; `enum pl08x_burst_size` and `enum pl08x_bus_width` encode hardware transfer geometry. `pl08x_filter_id()` is exported only when `CONFIG_AMBA_PL08X` is enabled and otherwise compiles to a false-returning stub.

## Control Flow
There is no runtime flow in this header beyond the `CONFIG_AMBA_PL08X` conditional. Drivers or platform data providers populate `pl08x_platform_data`; the PL08x driver later matches DMA requests through channel data and may call `get_xfer_signal()` before a transfer and `put_xfer_signal()` after completion.

## Dependencies
The header depends on `linux/dmaengine.h` for DMA channel and slave map types and `linux/interrupt.h` for kernel interrupt-related declarations pulled into platform DMA contexts. It uses fixed-width kernel types such as `u8`, `u32`, `dma_addr_t`, and `bool`.

## Integration Points
The primary integration point is board or platform registration of an AMBA PL08x device. DMA consumers may also use `pl08x_filter_id()` with dmaengine channel lookup when the driver is built. The `dma_slave_map` fields connect this legacy platform-data interface to dmaengine slave matching.

## Risks
Signal ranges and mux values are platform-specific; incorrect values can silently route DMA to the wrong peripheral or block simultaneous users of multiplexed signals. `addr` can be left unspecified only if another API configures the transfer address, so mismatched assumptions between platform data and clients are a risk. The disabled-config stub for `pl08x_filter_id()` always returns false, so callers must tolerate no channel match.

## Test and Build Signals
Build coverage is governed by `CONFIG_AMBA_PL08X` and platform code that instantiates PL08x devices. Useful test signals include successful DMA slave channel resolution, memcpy DMA operation, mux callback balance, and transfer behavior on platforms with both static and multiplexed request lines.
