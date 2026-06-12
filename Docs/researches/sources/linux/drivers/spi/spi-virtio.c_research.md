# Research: sources/linux/drivers/spi/spi-virtio.c

## Purpose
This file implements a Virtio SPI bus driver. It exposes a virtio device with ID `VIRTIO_ID_SPI` as a Linux SPI controller and translates each SPI transfer into one virtqueue request containing a virtio SPI transfer header, optional TX payload, optional RX payload, and a result trailer.

## Important APIs/Data Structures
`struct virtio_spi_req` owns one in-flight request: completion, original TX/RX buffer pointers, cacheline-aligned `struct spi_transfer_head`, and `struct spi_transfer_result`. `struct virtio_spi_priv` stores the virtio device, the single request virtqueue, and cached config fields for supported modes and maximum frequency.

Important functions are `virtio_spi_transfer_one()`, `virtio_spi_set_delays()`, `virtio_spi_read_config()`, `virtio_spi_find_vqs()`, `virtio_spi_del_vq()`, `virtio_spi_freeze()`, and `virtio_spi_restore()`.

## Control Flow
Probe allocates a managed SPI host, stores private state in both SPI and virtio device data, reads config space, installs `transfer_one`, creates the single virtqueue named `spi-rq`, registers a managed reset/delete-vqs cleanup action, and registers the SPI controller.

During a transfer, `virtio_spi_transfer_one()` allocates a request, fills the transfer header with chip select, bits per word, mode, bus widths, frequency, `cs_change`, and converted delays. It builds output scatterlists for the header and optional TX payload, input scatterlists for optional RX payload and result, submits them to the virtqueue, kicks the device, waits for completion from `virtio_spi_msg_done()`, then maps virtio result codes to Linux errors.

Freeze suspends the SPI controller, resets the virtio device, and deletes virtqueues. Restore recreates the virtqueue and resumes the SPI controller.

## Dependencies
The driver depends on the virtio core, virtio ring API, `linux/virtio_spi.h` protocol structures and result codes, SPI core delay conversion, completions, scatterlists, managed SPI controller registration, and PM freeze/restore hooks.

## Integration Points
`virtio_spi_read_config()` maps virtio config capabilities into SPI controller fields: `num_chipselect`, supported CPOL/CPHA/CS_HIGH/LSB_FIRST/LOOP modes, dual/quad/octal TX/RX flags, `bits_per_word_mask`, and maximum frequency. Static assertions verify that shared virtio mode bits match Linux SPI mode bit values where direct masking is used.

## Risks
The implementation intentionally allows only one transfer in flight because it waits synchronously after each virtqueue kick. Delay conversion failures abort the transfer before queue submission. The RX scatterlist is inserted using the same `sgs` array index progression as output entries, so correct out/in counts are critical. Config changes after probe are not re-read except through the initial probe path. Device-side result validation is limited to translating the result enum; malformed lengths are not otherwise interpreted.

## Test/Build Signals
Build coverage needs virtio, virtio ring, SPI core, and the virtio SPI protocol header. Runtime signals include successful `VIRTIO_ID_SPI` binding, correct capability exposure in `/sys` or child device probing, transfers returning `VIRTIO_SPI_TRANS_OK`, expected `-EINVAL` and `-EIO` translation for device-side errors, RX/TX payload integrity, delay fields observed by the virtio backend, and successful freeze/restore cycles.
