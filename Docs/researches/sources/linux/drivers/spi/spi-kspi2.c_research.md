# Research: sources/linux/drivers/spi/spi-kspi2.c

## Purpose
KEBA SPI host controller type 2 auxiliary driver for an FPGA IP core. It performs byte-by-byte polling transfers, uses a hardware semaphore for shared controller ownership, and registers board-described SPI devices.

## Important APIs/Data Structures
- `struct kspi2` stores the KEBA auxiliary device, MMIO base, SPI host, detected base clock, control register shadow, and registered child devices.
- `struct keba_spi_auxdev` supplies IO resource and `spi_board_info` array through `linux/misc/keba.h`.
- SPI hooks: `setup`, `prepare_transfer_hardware`, `unprepare_transfer_hardware`, `prepare_message`, `set_cs`, and `transfer_one`.
- Hardware registers include clock frequency, control, status, data, and chip-select number.

## Control Flow
- `kspi2_probe()` allocates a host, links the auxiliary KEBA wrapper, maps MMIO, reads base-clock encoding, initializes control/CS registers, configures SPI host hooks, registers the controller, and creates known child SPI devices with `spi_new_device()`.
- `kspi2_prepare_hardware()` locks the hardware semaphore by polling `IN_USE`; `kspi2_unprepare_hardware()` unlocks by writing `IN_USE`.
- `kspi2_prepare_message()` writes CPOL/CPHA bits through a shadowed control register.
- `kspi2_setup()` validates mode, byte-multiple word width, and speed bounds.
- `kspi2_transfer_one()` validates per-transfer word width/speed, programs the minimal divider, then sends/receives each byte through `kspi2_txrx_byte()`.
- `kspi2_remove()` unregisters devices created from board info.

## Dependencies
- Depends on auxiliary bus, KEBA misc definitions, SPI core, MMIO, and polling helpers.
- Base clock must be one of the hardware-encoded frequencies: 33.3, 50, 62.5, 100, or 125 MHz.

## Integration Points
- Registers auxiliary driver `kspi2` for auxiliary device name `keba.spi`.
- Uses board info from the parent KEBA device to instantiate SPI child devices after controller registration.
- Exposes 255 chip selects, CPOL/CPHA modes, and speed limits derived from detected base clock.

## Risks
- Transfers are byte-serial polling operations and can be slow for large messages.
- Hardware semaphore timeout blocks use for up to 10 seconds and indicates contention with non-Linux processors.
- Only bits-per-word values divisible by 8 are accepted, but transfer logic still operates one byte at a time.
- Child devices created manually must be unregistered on remove; partial registration failure triggers cleanup.

## Test/Build Signals
- Build requires auxiliary bus support, KEBA misc support, SPI core, and I/O polling.
- Probe tests should cover all clock encodings, undefined clock failure, controller registration, and child device registration/rollback.
- Runtime tests should cover semaphore lock/unlock, mode changes, CS selection/deassertion, speed divider calculation, byte TX/RX, timeout on BUSY, and remove cleanup.
