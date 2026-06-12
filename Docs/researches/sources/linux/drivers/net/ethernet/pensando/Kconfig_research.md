# Research: sources/linux/drivers/net/ethernet/pensando/Kconfig

## Purpose
This Kconfig file introduces the Pensando Ethernet vendor menu and the `CONFIG_IONIC` option that controls building the Pensando/AMD Ionic Ethernet NIC driver.

## Important APIs/Data Structures
`config NET_VENDOR_PENSANDO` is a vendor-level boolean that defaults to enabled and gates the submenu. `config IONIC` is a tristate option named "Pensando Ethernet IONIC Support". It depends on `64BIT`, `PCI`, and `PTP_1588_CLOCK_OPTIONAL`, and selects `NET_DEVLINK`, `DIMLIB`, `PAGE_POOL`, and `AUXILIARY_BUS`.

## Control Flow
During kernel configuration, disabling `NET_VENDOR_PENSANDO` hides the Ionic option. Enabling `IONIC` as built-in or module causes the Pensando Makefile hierarchy to include the Ionic driver objects. The selected symbols ensure dependent framework code is available for devlink, interrupt moderation, RX page pools, and auxiliary RDMA device exposure.

## Dependencies
The option is limited to 64-bit PCI systems and participates in optional PTP support through `PTP_1588_CLOCK_OPTIONAL`. It pulls in devlink, DIM, page-pool, and auxiliary-bus infrastructure. The help text points maintainers/users to `Documentation/networking/device_drivers/ethernet/pensando/ionic.rst`.

## Integration Points
`CONFIG_IONIC` is consumed by `sources/linux/drivers/net/ethernet/pensando/Makefile` and `sources/linux/drivers/net/ethernet/pensando/ionic/Makefile`. It also controls whether `ionic_phc.o` can be added when `CONFIG_PTP_1588_CLOCK` is enabled.

## Risks
Incorrect dependencies would surface as missing symbols or impossible build combinations. The selected `AUXILIARY_BUS` is required for the RDMA auxiliary-device path in `ionic_aux.c`; omitting it would break builds when RDMA capability code is compiled. Since the vendor option defaults to `y`, distro configs may expose the Ionic prompt broadly.

## Test/Build Signals
Configuration tests should cover `IONIC=y`, `IONIC=m`, and `IONIC=n`, with and without `CONFIG_PTP_1588_CLOCK`. Expected build signals are `ionic.o` inclusion under `CONFIG_IONIC` and no Pensando driver objects when the option is off.
