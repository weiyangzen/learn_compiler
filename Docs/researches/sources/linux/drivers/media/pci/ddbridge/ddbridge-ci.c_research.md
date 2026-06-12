# Research: sources/linux/drivers/media/pci/ddbridge/ddbridge-ci.c

## Purpose
`ddbridge-ci.c` implements Common Interface (CI/CAM) support for Digital Devices bridge ports. It provides EN50221 callback tables for internal CI hardware, XO2-based external CI hardware, and Sony CXD2099-based external CI modules, then attaches/detaches the selected implementation to a `ddb_port`.

## Important APIs/Data Structures
- Public functions are `ddb_ci_attach(struct ddb_port *port, u32 bitrate)` and `ddb_ci_detach(struct ddb_port *port)`.
- `struct dvb_ca_en50221 en_templ` and `en_xo2_templ` provide CAM attribute memory, CAM control, reset, shutdown, TS enable, and status callbacks.
- `struct ddb_ci` is allocated per CI port and stored through `port->en->data`.
- `cxd_cfgtmpl` configures CXD2099 attachment with bitrate, polarity, clock mode, max I2C size, and EN50221 pointer output.

## Control Flow
For internal CI, callbacks read/write bridge CI registers, wait for `CI_READY`, control CAM power/reset, enable TS by disabling bypass, and poll detect/ready bits from `CI_CONTROL`. `ci_attach()` allocates state, copies the internal callback template, and stores it in `port->en`. XO2 CI uses I2C register accesses through the port adapter, a cached `creg`, and XO2-specific reset/shutdown/TS-enable sequences; `ci_xo2_attach()` initializes the control register to shutdown state. Sony external CI calls `dvb_module_probe()` for `cxd2099`, passing a config that returns `port->en`. `ddb_ci_attach()` selects one path based on `port->type`, then calls `dvb_ca_en50221_init()`. Detach unregisters the DVB device if present, releases EN50221, releases any CXD2099 module client, conditionally frees allocated CI state, and clears `port->en`.

## Dependencies
The file depends on ddbridge core structures and register macros from `ddbridge.h`/`ddbridge-regs.h`, low-level MMIO helpers from `ddbridge-io.h`, I2C helpers from `ddbridge-i2c.h`, DVB CA EN50221 APIs, and the `cxd2099` CAM bridge driver header/module.

## Integration Points
The ddbridge core calls `ddb_ci_attach()` for CI-capable ports after port/frontend setup and calls `ddb_ci_detach()` during teardown. `DVB_DDBRIDGE` build membership is provided by the local Makefile, and Kconfig autoselects `DVB_CXD2099` when media subdriver autoselection is active.

## Risks
Timeout helpers return `-1` rather than standard errno values in several internal paths. Internal attribute memory checks `address > CI_BUFFER_SIZE`, leaving `address == CI_BUFFER_SIZE` to wrap via the masked offset. XO2 I2C operations often ignore write errors in reset/shutdown paths. Detach always calls `dvb_module_release()` with `port->dvb[0].i2c_client[0]`, so state consistency matters between native and CXD2099 paths. CI behavior is timing-sensitive around power/reset delays.

## Test/Build Signals
Build signals include successful compilation with DVB CA and CXD2099 headers. Runtime validation requires CAM insertion detection, EN50221 initialization success, CAM reset/shutdown/TS enable, attribute/control reads and writes, encrypted service descrambling, and clean module unload. Logs such as `CXD2099AR attach failed` identify external Sony CI attach failures.
