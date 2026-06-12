# Research: sources/linux/include/linux/usb/ljca.h

## Purpose
Defines the Linux interface for Intel La Jolla Cove Adapter USB auxiliary clients, including shared transfer and event callback APIs.

## Important APIs/Data Structures
`struct ljca_client` wraps an auxiliary device with adapter reference, type, ID, endpoint information, and private data. `struct ljca_gpio_info`, `struct ljca_i2c_info`, and `struct ljca_spi_info` describe child-controller capabilities. `ljca_register_event_cb`/`ljca_unregister_event_cb` manage asynchronous event callbacks. `ljca_transfer` and `ljca_transfer_noack` send command payloads with or without acknowledgement.

## Control Flow
The LJCA USB core enumerates child functions as auxiliary devices. Child drivers recover `struct ljca_client`, register event callbacks if needed, and issue command transfers to the adapter. Event callbacks receive command IDs and event payloads asynchronously.

## Dependencies
Depends on auxiliary bus infrastructure, USB transport implementation, and fixed-size integer types. GPIO, I2C, and SPI child drivers consume the capability structures.

## Integration Points
Integrates a composite USB adapter with Linux auxiliary bus children for GPIO/I2C/SPI functionality.

## Risks
Command payload lengths and endpoint IDs must match adapter firmware expectations. Event callbacks need lifetime management against auxiliary-device removal. `transfer_noack` can hide firmware-side failures.

## Test/Build Signals
Signals include auxiliary child probing, GPIO/I2C/SPI capability discovery, successful acknowledged command round trips, no-ack command behavior, event callback registration/removal, and disconnect races.
