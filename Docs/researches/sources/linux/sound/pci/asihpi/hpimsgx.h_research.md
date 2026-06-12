# Research: sources/linux/sound/pci/asihpi/hpimsgx.h

## Purpose

`hpimsgx.h` exposes the extended HPI message entry point used by the ASI HPI Linux driver. It also defines the sentinel used when an operation targets all adapters.

## Important APIs and Data Structures

The header defines `HPIMSGX_ALLADAPTERS` as `0xFFFF`, declares `hpi_send_recv_ex(struct hpi_message *phm, struct hpi_response *phr, void *h_owner)`, and aliases `HPI_MESSAGE_LOWER_LAYER` to `hpi_send_recv_ex`.

## Control Flow

The header has no runtime control flow. It directs callers to the extended message path where owner-aware dispatch and response caching are implemented.

## Dependencies

It includes `hpi_internal.h` for message and response structure definitions. Consumers also depend on `hpios.h` indirectly for owner semantics and lower-layer locking in the implementation.

## Integration Points

`hpioctl.c` uses `hpi_send_recv_ex()` for user-space file owners and kernel owner calls. `hpimsgx.c` implements the function. The `HPI_MESSAGE_LOWER_LAYER` macro lets HPI code refer to the platform-selected lower transport without spelling out the function name.

## Risks

The `void *h_owner` contract is intentionally opaque; callers must pass stable owner identities. Misusing `HPIMSGX_ALLADAPTERS` outside cleanup/reset-style paths can bypass normal adapter-index validation expectations.

## Test and Build Signals

Build signals are clean inclusion by ASI HPI files and no mismatch with the implementation prototype. Runtime signals are indirect and include correct owner cleanup behavior and successful dispatch through the lower-layer macro where used.
