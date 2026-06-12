# Research: sources/linux/drivers/media/usb/pwc/pwc-dec1.h

## Purpose
This header defines the private state and initializer declaration for first-generation PWC decoder support.

## Important APIs/data structures
`struct pwc_dec1_private` contains a single `int version`. The declared API is `pwc_dec1_init(struct pwc_device *pdev, const unsigned char *cmd)`.

## Control flow
There is no local control flow. Consumers embed `struct pwc_dec1_private` in `struct pwc_device` and call the initializer when codec1 compressed mode is selected.

## Dependencies
The header includes `<linux/mutex.h>` but does not use it directly in the displayed structure. It forward-declares `struct pwc_device`.

## Integration points
`pwc-ctrl.c` includes this header to initialize codec1 state, and `pwc.h` is expected to embed or reference the private decoder structure.

## Risks
The header suggests decoder state exists, but no codec1 decompressor is provided in the listed files. Consumers must not assume full codec1 compressed output support from this declaration alone.

## Test/build signals
Compile-time signals include consistent embedding of `struct pwc_dec1_private` and successful resolution of `pwc_dec1_init()`. Runtime decompression validation belongs to `pwc-uncompress.c`, which currently rejects codec1 compressed YUV.
