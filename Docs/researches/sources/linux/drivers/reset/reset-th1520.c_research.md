# Research: sources/linux/drivers/reset/reset-th1520.c

## Purpose
Implements reset controllers for multiple T-HEAD TH1520 reset domains, including main, AP, DSP, miscellaneous, video input, and video processing blocks.

## Important APIs/Data Structures
`struct th1520_reset_map` maps a reset ID to register offset and bit mask. `struct th1520_reset_data` selects a map and count per compatible. `struct th1520_reset_priv` stores the regmap, reset controller, and active map.

## Control Flow
Probe selects match data, maps the MMIO resource, creates a 32-bit regmap, optionally initializes GPU reset bits to asserted state for the main compatible, fills `rcdev`, and registers it. Assert clears the mapped bit; deassert sets it. No status or pulse reset op is provided.

## Dependencies
Depends on platform MMIO, regmap-mmio, OF match data, reset-controller core, and TH1520 reset binding IDs included indirectly by reset IDs in the file.

## Integration Points
Compatible strings include `thead,th1520-reset`, `thead,th1520-reset-ap`, `thead,th1520-reset-dsp`, `thead,th1520-reset-misc`, `thead,th1520-reset-vi`, and `thead,th1520-reset-vp`. Consumers choose IDs from the domain-specific tables.

## Risks
The implementation trusts reset IDs to index valid table entries. Because assert is bit-clear and deassert is bit-set across all maps, any reset line with opposite polarity would need separate handling. The large sparse tables are easy to misalign with bindings.

## Test/Build Signals
Build should catch missing reset ID definitions and table syntax. Runtime validation should cover one reset from each compatible/domain and confirm GPU reset initialization on the main block.
