# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_sdlb.c

## Purpose
Manages Sparx5 service dual leaky bucket groups used by PSFP flow meters. It defines rate groups, computes token intervals, and maintains hardware linked lists of leak buckets per group.

## Important APIs/Data Structures
The file defines `sdlb_groups[SPX5_SDLB_GROUP_CNT]` and exposes `sparx5_get_sdlb_group()`, `sparx5_sdlb_clk_hz_get()`, `sparx5_sdlb_pup_token_get()`, `sparx5_sdlb_group_get_by_rate()`, `sparx5_sdlb_group_get_by_index()`, `sparx5_sdlb_group_add()`, `sparx5_sdlb_group_del()`, and `sparx5_sdlb_group_init()`. `struct sparx5_sdlb_group` carries `max_rate`, `min_burst`, `frame_size`, and computed `pup_interval`.

## Control Flow
Initialization computes threshold shift and PUP interval for each group and writes group configuration registers. Add inserts a leak bucket at the head of a group list; delete finds previous/next/first entries and updates the circular self-linked list, disabling the group if empty. Group selection scans from lowest-rate group upward in reverse index order and avoids groups that exceed PUP interval occupancy rules.

## Dependencies
Depends on register macros in `sparx5_main_regs.h`, `sparx5_main.h`, `sparx5_clk_period()`, and device ops `get_sdlb_group()`.

## Integration Points
`sparx5_psfp.c` calls group selection, add/delete, and initialization. `sparx5_police.c` uses group data and token conversion when programming service policers.

## Risks
The linked list is stored in hardware registers; bad first/next handling can strand or loop buckets. `sparx5_sdlb_group_get_count()` returns zero for a singular list due to its termination pattern, so capacity logic should be reviewed against hardware expectations. Rate units differ between bps and kbit/s across callers.

## Test/Build Signals
Runtime tests include adding and deleting multiple police actions with different rates, checking group selection and no leaked buckets, and observing expected traffic policing. Build checks validate SDLB constants and field macros.
