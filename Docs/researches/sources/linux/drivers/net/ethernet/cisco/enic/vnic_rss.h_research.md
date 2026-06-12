# Research: sources/linux/drivers/net/ethernet/cisco/enic/vnic_rss.h

## Purpose
This header defines ENIC RSS key and CPU indirection-table payload layouts used with firmware RSS commands.

## Important APIs/Data Structures
- `ENIC_RSS_BYTES_PER_KEY`, `ENIC_RSS_KEYS`, and `ENIC_RSS_LEN` define a 40-byte RSS key spread over four padded chunks.
- `union vnic_rss_key` exposes both structured bytes and raw 64-bit words.
- `union vnic_rss_cpu` defines 32 padded CPU entries and a raw 64-bit view.

## Control Flow
No code executes here. Callers populate the unions in DMA memory and pass physical addresses to `CMD_RSS_KEY` or `CMD_RSS_CPU` through `enic_set_rss_key()`/`enic_set_rss_cpu()`.

## Dependencies
Uses fixed-width Linux integer types and firmware's expected padded layout.

## Integration Points
Used by ENIC RSS setup code and firmware command wrappers in `enic_res.c`.

## Risks
The raw and structured views must remain layout-compatible with firmware. Incorrect padding or length values can corrupt RSS programming.

## Test/Build Signals
Build validates union definitions. Runtime RSS hash distribution and firmware command success validate layout.
