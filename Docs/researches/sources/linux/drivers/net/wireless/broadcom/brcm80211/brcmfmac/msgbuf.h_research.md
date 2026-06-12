# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/msgbuf.h

## Purpose

`msgbuf.h` declares the public interface and ring sizing constants for the brcmfmac message-buffer protocol. It also provides non-PCIe stubs so callers can compile when msgbuf support is disabled.

## Important APIs/Data Structures

- Ring capacity constants define maximum items for H2D control submit, RX post submit, D2H control complete, TX complete, RX complete, and per-flow TX flowrings.
- Ring item-size constants define the firmware-visible size of each ring entry, including pre-v7 and current TX/RX completion item sizes.
- `struct msgbuf_buf_addr` is a little-endian high/low DMA address pair used inside message records.
- Public functions are `brcmf_proto_msgbuf_rx_trigger`, `brcmf_msgbuf_delete_flowring`, `brcmf_proto_msgbuf_attach`, and `brcmf_proto_msgbuf_detach` when PCIe is enabled.
- Stubbed attach/detach functions return `0` or no-op when `CONFIG_BRCMFMAC_PCIE` is not enabled.

## Control Flow

The header has no runtime logic except compile-time selection. In PCIe builds, real functions from `msgbuf.c` are declared. In non-PCIe builds, attaching msgbuf is a successful no-op and detach is empty, allowing common code to compile without linking the msgbuf implementation.

## Dependencies

The header refers to `struct brcmf_pub` and `struct device`, and it relies on little-endian integer types. It is conditionally tied to `CONFIG_BRCMFMAC_PCIE`.

## Integration Points

Bus setup code uses the constants to size common rings and flowrings consistently with the protocol implementation. PCIe interrupt handling can call `brcmf_proto_msgbuf_rx_trigger`. Core attach/detach paths call the attach/detach declarations or stubs depending on configuration. Flowring teardown uses `brcmf_msgbuf_delete_flowring`.

## Risks

Ring sizes and item sizes are firmware ABI values. Changing them independently of bus allocation logic or firmware expectations can corrupt ring parsing. The pre-v7 item-size constants indicate protocol-version sensitivity; version selection must remain consistent outside this header. Stub behavior can hide accidental msgbuf attach attempts in non-PCIe builds, so configuration coverage matters.

## Test/Build Signals

Build signals should cover PCIe-enabled and PCIe-disabled configurations. Runtime signals in PCIe builds include successful ring initialization, attach, RX trigger processing, and flowring deletion. ABI-sensitive tests should verify item sizes used by bus ring allocation match the message structs consumed by `msgbuf.c`.
