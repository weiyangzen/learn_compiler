# Research: sources/linux/drivers/memory/renesas-rpc-if.c

## Purpose
This file implements the Renesas RPC-IF core platform driver and its newer xSPI backend variant. It owns register mapping, reset and clock lifetime, low-level transfer preparation, manual transfer execution, direct-map reads, and xSPI direct-map writes. It does not bind directly as a flash driver; instead it creates a child platform device named `rpc-if-spi` for JEDEC SPI NOR children or `rpc-if-hyperflash` for CFI HyperFlash children.

## Important APIs and Data Structures
The exported API is `rpcif_sw_init()`, `rpcif_hw_init()`, `rpcif_prepare()`, `rpcif_manual_xfer()`, `rpcif_dirmap_read()`, and `xspi_dirmap_write()`. These functions are the integration surface for the child flash drivers and all wrap access with runtime power management where hardware access is needed.

`struct rpcif_priv` is the private hardware state: MMIO bases, `regmap`, reset, clocks, virtual child device, mapped memory size, prepared command fields, transfer direction, bus width, xSPI protocol, and transfer buffer state. `struct rpcif_impl` abstracts the two hardware programming models through `hw_init`, `prepare`, `manual_xfer`, and `dirmap_read` callbacks plus the status register and completion bit. `struct rpcif_info` selects the regmap config, implementation callbacks, controller type, and RPC-IF STRTIM value from the OF match data.

The RPC-IF regmap uses custom read/write accessors so `SMRDR*` and `SMWDR*` are accessed with the width matching `rpc->xfer_size`. The xSPI regmap is simple 32-bit MMIO. Volatile register tables mark data/status registers that must not be cached.

## Control Flow
Probe first inspects the first DT child to decide whether the child platform device should be SPI NOR or HyperFlash oriented. It maps the named `regs` and `dirmap` resources, initializes the appropriate regmap, obtains reset and optional `spix2`/`spi` clocks, stores `rpcif_priv`, and registers the virtual child.

Initialization goes through `rpcif_hw_init()`. The RPC-IF implementation optionally resets and applies RZ/G2L PHY timing, sets HyperFlash or SPI bus size, disables DMA transfer mode, programs PHY timing fields, refreshes direct-read state, and sets SSL delay fields. The xSPI implementation resets the controller, clears wrapper state, configures link I/O defaults, disables calibration, clears pending manual transfer request state, and enables command-complete interrupts.

Operation setup goes through `rpcif_prepare()`. The RPC-IF path converts `struct rpcif_op` phases into SM command, option, address, dummy, DDR, enable, and data direction fields. The xSPI path records command/address/dummy/data length and derives a protocol value such as `PROTO_1S_4S_4S` from command/address/data bus widths.

Manual transfers use the selected backend. RPC-IF manual writes and reads break transfers into 1/2/4/8 byte chunks, program SM registers, wait for `RPCIF_CMNSR_TEND`, and reset hardware on timeout. Addressless reads are special-cased through direct-read mode because manual mode corrupts such data. xSPI manual transfers similarly chunk up to 8 bytes, program `CDTBUF`, `CDABUF`, data buffers, set `TRREQ`, poll `XSPI_INTS_CMDCMP`, and clear completion.

Direct-map reads program either RPC-IF direct-read registers or xSPI command-map registers before copying from the memory window. xSPI direct-map writes configure command-map write state, cap each write at `MWRSIZE_MAX`, copy into the direct map, and pushes short pending writes.

## Dependencies
The file depends on Linux platform driver, OF, regmap, reset, clock, PM runtime, and MMIO APIs. It includes `<memory/renesas-rpc-if.h>` for the public `struct rpcif`/`struct rpcif_op` contract and local register definition headers `renesas-rpc-if-regs.h` and `renesas-xspi-if-regs.h`.

## Integration Points
OF compatibles select per-SoC data for `renesas,r8a7796-rpc-if`, `renesas,rcar-gen3-rpc-if`, `renesas,rcar-gen4-rpc-if`, `renesas,rzg2l-rpc-if`, and `renesas,r9a09g047-xspi`. Child flash drivers interact through the exported RPC-IF API and the virtual platform device created by probe. Runtime PM and sleep PM integrate by enabling clocks during resume and disabling them during suspend.

## Risks
The register accessors require `xfer_size` to be set before touching the SM data registers; stale or invalid size state returns errors or could select the wrong MMIO width. Transfer completion relies on one-second polling timeouts and resets the controller after failures, so callers must tolerate failed commands. Direct-map operations clamp at the memory window boundary by masking offsets with `size - 1`, which assumes the mapped size semantics match the hardware aperture. xSPI protocol selection can leave `proto` zero for unsupported bus-width combinations.

## Test and Build Signals
Build coverage requires the Renesas memory controller driver and the public RPC-IF header to compile with the selected SoC configs. Runtime signals include successful probe with a recognized child flash compatible, child platform device creation, command completion without timeout, direct-map reads returning bounded lengths, and xSPI writes returning at most `MWRSIZE_MAX`. Suspend/resume testing should verify both clocks are restored before child flash accesses resume.
