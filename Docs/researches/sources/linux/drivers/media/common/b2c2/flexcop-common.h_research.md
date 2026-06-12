# Research: sources/linux/drivers/media/common/b2c2/flexcop-common.h

## Purpose
This header defines the shared B2C2 FlexCop device model and function contracts used by the common and bus-specific FlexCop DVB drivers.

## Important APIs/Data Structures
Key structures include `struct flexcop_dma`, `struct flexcop_i2c_adapter`, and `struct flexcop_device`. The device state contains bus type/revision, DVB adapter/frontend/demux/net fields, I2C adapters, feed counts, MAC address, hardware ops, and bus-specific storage. It declares initialization/exit, DMA, EEPROM, I2C, SRAM, frontend, revision, PID filter, SMC, and MAC filter helpers.

## Control Flow
The header has no executable flow. It provides the contracts used by common implementation files such as EEPROM and frontend/tuner code and by bus-specific drivers that allocate and initialize `struct flexcop_device`.

## Dependencies
It depends on DVB demux/frontend/net APIs, I2C, PCI DMA types, and local FlexCop register/type definitions included through other headers.

## Integration Points
`flexcop-eeprom.c` and `flexcop-fe-tuner.c` use the declared device structure and helper prototypes. The B2C2 Makefile links implementations into `b2c2-flexcop.o`.

## Risks
Because this is a broad shared header, structure layout and prototype changes can break multiple bus drivers. Hardware callback pointers must be initialized before common helpers call register/I2C operations.

## Test/Build Signals
Build success across B2C2 common and bus-specific modules validates type/prototype compatibility. Runtime signals include successful device initialization, frontend attach, EEPROM MAC reads, PID filtering, and DMA setup.
