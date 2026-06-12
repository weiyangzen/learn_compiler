# Research: sources/linux/drivers/net/ipa/ipa_endpoint.h

## Purpose
`ipa_endpoint.h` defines the IPA endpoint contract shared by the core driver, GSI callbacks, modem netdev, interrupt logic, QMI setup, and data tables. It names endpoint roles, describes per-endpoint TX/RX configuration, and exposes lifecycle and data-path APIs.

## Important APIs/Data Structures
`enum ipa_endpoint_name` gives stable semantic endpoint slots such as AP command TX, AP LAN RX, AP modem TX/RX, and modem-side peers. `IPA_ENDPOINT_MAX` is the software-supported maximum endpoint ID. `struct ipa_endpoint_tx` stores sequencer and status endpoint configuration. `struct ipa_endpoint_rx` stores buffer sizing, padding, aggregation timing, hard/soft aggregation behavior, EOF close, and HOLB drop. `struct ipa_endpoint_config` combines direction-independent fields with TX/RX-specific unions.

`struct ipa_endpoint` is the runtime endpoint object. It links an IPA endpoint to its GSI execution environment, channel, event ring, direction, endpoint ID, default config, netdev, SKB fragment limit, and RX replenish state. `enum ipa_replenish_flag` defines the internal RX replenish state bits.

## Control Flow
The header exposes init/exit, config/deconfig, setup/teardown, enable/disable, suspend/resume, default-route control, TX submission, GSI transaction completion/release callbacks, and modem-specific pause/reset helpers. Callers are expected to initialize endpoints from platform data before hardware config, configure availability once IPA registers are accessible, set up endpoint registers after GSI setup, and only then enable data endpoints.

## Dependencies
The header includes Linux types and workqueue support, plus IPA register and version definitions for embedded enum types. It forward-declares `struct ipa`, `struct gsi_trans`, `struct sk_buff`, `struct net_device`, and `struct ipa_gsi_endpoint_data` to avoid broad include coupling.

## Integration Points
`ipa_main.c` owns the high-level lifecycle. `ipa_gsi.c` calls the transaction callbacks. `ipa_modem.c` uses SKB TX and endpoint power-state APIs for the rmnet device. `ipa_interrupt.c` uses endpoint IDs for TX suspend interrupt management. IPA data files populate `struct ipa_gsi_endpoint_data`, which this interface consumes.

## Risks
The union in `struct ipa_endpoint_config` requires direction-correct access. Endpoint names are stable semantic indexes, not hardware endpoint IDs. Callers must respect power and setup ordering; most exported functions assume initialized bitmaps, mapped registers, and valid `ipa->name_map` entries.

## Test/Build Signals
Compile failures will expose mismatched enum dependencies from `ipa_reg.h` or missing forward declarations. Runtime validation is mostly implemented in `ipa_endpoint.c`. A healthy build also depends on endpoint data tables providing the mandatory AP command, LAN RX, and AP modem TX/RX entries.
