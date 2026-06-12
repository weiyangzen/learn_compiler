# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-rds-gen.c

## Purpose
`vivid-rds-gen.c` generates synthetic RDS/RBDS block data for the vivid radio test driver. It fills 57 RDS groups with PI, PTY, PS name, radio text, filler groups, and time.

## Important APIs/Data Structures
Exports are `vivid_rds_generate()` and `vivid_rds_gen_fill()`. Internal helpers include `vivid_get_di()` for decoder information bits. Key data is `struct vivid_rds_gen`, especially `data[VIVID_RDS_GEN_BLOCKS]`, PI/PTY flags, PS name, and radiotext.

## Control Flow
`vivid_rds_gen_fill()` sets default generator fields from frequency and alternate/RBDS mode. `vivid_rds_generate()` iterates through all 57 groups, initializes common A/B/D blocks, then emits group 0B for PS name, group 2A for radiotext, group 4A for date/time, or 15B filler groups. Time conversion uses current real time and system timezone.

## Dependencies
It depends on kernel time/string APIs, V4L2 RDS block constants, and the RDS generator header.

## Integration Points
`vivid-radio-common.c` fills/generates data when radio frequency or RDS mode changes. RX read and TX write paths consume or overwrite `rds->data` for block I/O and loopback.

## Risks
RDS bit packing is dense and standards-sensitive; small shifts or block-type mistakes alter userspace decoding. Generated time depends on `sys_tz` and current real time, so exact block payloads are time-variable. PS/radiotext strings must remain sized to the header layout.

## Test/Build Signals
Build signals include V4L2 RDS constants and time API availability. Runtime signals are decodable RDS groups, alternating radiotext/PTY behavior, and correct block cadence through RX reads.
