# Research: sources/linux/drivers/pmdomain/actions/owl-sps.c

## Purpose
`owl-sps.c` implements a generic PM-domain provider for Actions Semi Owl Smart Power System power gates on S500, S700, and S900 SoCs.

## Important APIs/Data Structures
SoC data is represented by `struct owl_sps_domain_info` and `struct owl_sps_info`. Runtime provider state uses `struct owl_sps` with MMIO base and onecell genpd data, and `struct owl_sps_domain` wrapping `struct generic_pm_domain`.

## Control Flow
At postcore init, the platform driver registers. Probe fetches match data, allocates provider state sized for the SoC domain count, maps SPS registers, initializes every domain with `pm_genpd_init()`, stores each domain in `genpd_onecell_data`, and registers an OF onecell provider. Power-on/off callbacks compute masks from table bits and call `owl_sps_set_pg()`.

## Dependencies
The driver depends on OF matching, MMIO mapping through `of_io_request_and_map()`, generic PM-domain APIs, property/match-data helpers, dt-binding domain IDs, and the helper exported from `owl-sps-helper.c`.

## Integration Points
Device-tree nodes with compatibles `actions,s500-sps`, `actions,s700-sps`, or `actions,s900-sps` provide power domains to consumers via standard `power-domains` phandles. Kconfig selects the helper object when this provider is enabled.

## Risks
S700/S900 table entries omit explicit ack bits, so they rely on zero-valued ack behavior; any hardware that requires separate ack bits would need table updates. Domains marked `GENPD_FLAG_ALWAYS_ON` must not be powered down by consumers. Mapping uses a requested resource name and no remove path, matching built-in/postcore expectations.

## Test/Build Signals
Build with `CONFIG_OWL_PM_DOMAINS`. Runtime tests should validate provider registration, onecell index mapping to dt-binding IDs, on/off transitions for S500 acked domains, always-on CPU domains staying active, and timeout/error propagation from `owl_sps_set_pg()`.
