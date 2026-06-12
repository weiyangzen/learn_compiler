# Research: sources/linux/drivers/mailbox/exynos-mailbox.c

## Purpose
This driver exposes the Google GS101/Samsung Exynos ACPM mailbox as a doorbell-style mailbox controller. It supports generating doorbell interrupts to firmware-controlled channels; receive interrupts are masked and not implemented.

## Important APIs/Data Structures
- `struct exynos_mbox` stores the MMIO register base and mailbox controller pointer.
- `struct exynos_mbox_msg` from `linux/mailbox/exynos-message.h` supplies `chan_id` and `chan_type`.
- `exynos_mbox_chan_ops` provides `send_data` only.
- `EXYNOS_MBOX_CHAN_COUNT` is derived from the supported doorbell bit mask.

## Control Flow
Probe allocates private state, controller, and channels, maps the register resource, enables the `pclk` clock, initializes the mailbox controller, stores driver data, masks all interrupt sources, and registers the controller. OF translation accepts no mailbox arguments and returns the first currently unbound virtual channel. Send validates the requested channel ID, rejects non-doorbell channel types, and writes the channel bit to the interrupt generation register.

## Dependencies
The driver depends on OF compatible `google,gs101-mbox`, one MMIO resource, clock `pclk`, mailbox controller APIs, and the Exynos mailbox message header.

## Integration Points
Clients request a virtual mailbox channel without OF arguments and carry the actual hardware channel in the message object. The controller does not advertise txdone or receive callbacks; it is a send-only doorbell transport in this file.

## Risks
Channel allocation is virtual and based on first free `mbox->chans[i].cl`, so client lifetime matters. Invalid message pointers are not checked before dereference. Since interrupts are masked and receive is unsupported, any client expecting inbound mailbox data will not work with this implementation.

## Test/Build Signals
Build should validate the external Exynos message type and clock handling. Runtime tests should cover clock enable failure, no-argument OF translation, invalid channel and unsupported type rejection, and correct bit writes for all 16 doorbell channels.
