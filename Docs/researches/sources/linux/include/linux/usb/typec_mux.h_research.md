# Research: sources/linux/include/linux/usb/typec_mux.h

## Purpose
Declares the Type-C orientation switch and mode mux provider/consumer APIs. It lets connector controllers and altmode drivers request physical routing changes without knowing the concrete switch or mux device implementation.

## Important APIs/Data Structures
Important types are `typec_switch_desc`, `typec_switch_dev`, `typec_mux_state`, `typec_mux_desc`, and `typec_mux_dev`. Public APIs acquire switch or mux handles through fwnodes or devices, set orientation or mux state, register/unregister providers, and store provider driver data. Disabled-config stubs return `ERR_PTR(-EOPNOTSUPP)` or no-op values.

## Control Flow
A provider registers a switch or mux with a setter callback. A Type-C controller or altmode code resolves the provider from firmware node references, calls `typec_switch_set` for cable orientation and `typec_mux_set` for USB/altmode state, then releases the handle when done.

## Dependencies
Includes `linux/err.h`, `linux/property.h`, and `linux/usb/typec.h`; forward declarations keep consumers decoupled from device internals. Firmware-node lookup is central to binding connectors to routing hardware.

## Integration Points
Sits between Type-C port management, USB role/PHY routing, DisplayPort or Thunderbolt altmode drivers, and board-specific mux/switch providers. `typec_retimer.h` follows a similar provider-consumer pattern for signal conditioning hardware.

## Risks
Firmware graph mistakes can make mux lookup fail or route the wrong connector. Callers must handle optional providers and disabled Type-C mux support. The mux state carries raw mode and altmode pointers, so lifetime and sequencing relative to altmode unregister are important.

## Test/Build Signals
Compile signals include builds with and without Type-C mux support. Runtime validation should cover fwnode lookup, orientation flips, USB-only mode, alternate-mode activation, provider unregister, and graceful behavior when no mux is present.
