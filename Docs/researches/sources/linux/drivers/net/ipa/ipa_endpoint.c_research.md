# Research: sources/linux/drivers/net/ipa/ipa_endpoint.c

## Purpose
`ipa_endpoint.c` implements IPA endpoint validation, hardware programming, enable/disable, suspend/resume, TX SKB submission, RX buffer replenishment, RX completion parsing, and modem crash recovery helpers. It is the main bridge between IPA endpoint configuration data and GSI channels.

## Important APIs/Data Structures
The public entry points are `ipa_endpoint_init()`, `ipa_endpoint_exit()`, `ipa_endpoint_config()`, `ipa_endpoint_deconfig()`, `ipa_endpoint_setup()`, `ipa_endpoint_teardown()`, `ipa_endpoint_enable_one()`, `ipa_endpoint_disable_one()`, `ipa_endpoint_suspend_one()`, `ipa_endpoint_resume_one()`, `ipa_endpoint_skb_tx()`, transaction callbacks, default-route helpers, and modem reset/pause/HOLB helpers. It fills `struct ipa_endpoint` instances from `struct ipa_gsi_endpoint_data`, and maintains `ipa->defined`, `ipa->set_up`, `ipa->enabled`, `ipa->available`, `ipa->name_map`, and `ipa->channel_map`.

Internal status decoding uses `enum ipa_status_opcode`, `enum ipa_status_exception`, `enum ipa_status_mask`, and `enum ipa_status_field_id` to parse 32-byte IPA status records. RX replenishment is controlled by `IPA_REPLENISH_ENABLED`, `IPA_REPLENISH_ACTIVE`, and `IPA_REPLENISH_BATCH`.

## Control Flow
Initialization validates endpoint data, allocates state bitmaps, maps names/channels to endpoint records, and records filter-capable endpoints. Configuration reads hardware endpoint capabilities from `FLAVOR_0`, builds the `available` bitmap, and rejects unavailable or wrong-direction endpoint IDs. Setup programs AP endpoint registers, initializes delayed RX replenish work, and marks endpoints set up.

Endpoint programming writes endpoint config registers in a fixed order: control/delay or suspend state, checksum/NAT/header/header-extension/metadata mask/mode/aggregation/HOLB/deaggregation/resource-group/sequencer/status. Enable starts the GSI channel, enables TX suspend interrupts and replenishment for RX endpoints, and marks the endpoint enabled. Disable reverses RX replenishment/interrupt state before stopping the channel.

TX creates a GSI transaction from an SKB and its fragments, linearizing only if fragment count exceeds `skb_frag_max`. RX completion builds SKBs directly from pages when no status records are present, or parses status records and copies per-packet payloads out of aggregated buffers. Release callbacks free owned SKBs or pages.

## Dependencies
This file depends on GSI transaction/channel APIs, IPA register helpers, immediate command helpers, memory/table setup state, QMAP/rmnet headers, runtime endpoint data, interrupt suspend control, power clock rate, and modem netdev RX delivery. Version-specific behavior depends heavily on `ipa->version`.

## Integration Points
`ipa_main.c` calls endpoint init/config/setup/teardown in the driver lifecycle. `ipa_gsi.c` forwards transaction completion/release and queue accounting into this file. `ipa_modem.c` uses endpoint enable/disable/suspend/resume and SKB transmit. `ipa_interrupt.c` coordinates TX suspend interrupts for RX endpoints. `ipa_qmi.c` reads endpoint IDs from `ipa->name_map` for modem control endpoint advertisement.

## Risks
Register programming is version-sensitive; using fields unsupported on a version can corrupt configuration. RX aggregation reset has a special IPA v3.x path and must preserve suspend state. Replenishment races are controlled by bits and delayed work; missed retries can starve RX buffers. Status parsing assumes hardware-reported lengths are consistent with aggregation layout. Modem pause/reset helpers affect non-AP endpoints and must run with IPA powered.

## Test/Build Signals
Build-time signals include `BUILD_BUG_ON(!IPA_REPLENISH_BATCH)` and register field references that catch missing enum definitions. Runtime errors are logged for invalid endpoint data, unavailable IDs, wrong direction, GSI start/stop/suspend/resume failures, aggregation reset failures, malformed status messages, and missing transactions. Functional smoke signals include successful `ipa_setup()`, modem netdev traffic, replenishment progress, and absence of RX drops/status parse errors.
