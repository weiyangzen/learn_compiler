# Research: sources/linux/include/uapi/linux/virtio_i2c.h

## Purpose
Defines the user-visible virtio I2C adapter wire format. It lets a guest I2C controller driver and a virtio device exchange I2C message headers, flags, and completion status without depending on internal kernel structures.

## Important APIs/data structures
The file exports `VIRTIO_I2C_F_ZERO_LENGTH_REQUEST`, `VIRTIO_I2C_FLAGS_FAIL_NEXT`, `VIRTIO_I2C_FLAGS_M_RD`, `struct virtio_i2c_out_hdr`, `struct virtio_i2c_in_hdr`, and message status values `VIRTIO_I2C_MSG_OK` and `VIRTIO_I2C_MSG_ERR`. The out header carries address, padding, and flags; the in header carries the status byte.

## Control flow
There is no executable flow in the header. The ABI flow is that a driver prepares an outgoing header plus optional payload, marks read/write and failure-continuation semantics in flags, submits the buffers on the virtqueue, and later reads `status` from the incoming header.

## Dependencies
It includes `linux/const.h` for `_BITUL()` and `linux/types.h` for fixed-width UAPI integer types.

## Integration points
Integrates with virtio I2C front-end/back-end implementations and with `virtio_ids.h` via `VIRTIO_ID_I2C_ADAPTER`. The header is consumed by kernel drivers and user-space device model code that emulates the virtio I2C protocol.

## Risks
ABI compatibility depends on preserving field order, endianness, and reserved padding. Misinterpreting `VIRTIO_I2C_FLAGS_FAIL_NEXT` can change multi-message transaction semantics, especially for combined transfers.

## Test/build signals
A useful build signal is successful UAPI header compilation by C consumers. Runtime signals are virtio I2C transfer tests covering read, write, zero-length request negotiation, and error propagation through `VIRTIO_I2C_MSG_ERR`.
