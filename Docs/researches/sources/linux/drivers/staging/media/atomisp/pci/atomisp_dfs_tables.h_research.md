# Research: sources/linux/drivers/staging/media/atomisp/pci/atomisp_dfs_tables.h

## Purpose
This header declares the data model for AtomISP dynamic frequency scaling tables. It lets platform-specific DFS policy describe ISP clock choices as a function of image size, frame rate, and run mode.

## Important APIs/Data Structures
`struct atomisp_freq_scaling_rule` stores one frequency-selection rule: frame width, frame height, frames per second, ISP frequency, and AtomISP run mode. `struct atomisp_dfs_config` stores global frequency bounds plus a pointer and size for a rule table.

The only external symbol declared here is `dfs_config_cht_soc`, the Cherry Trail SoC DFS configuration defined elsewhere.

## Control Flow
The header has no executable flow. It defines lookup inputs consumed by AtomISP frequency-scaling code outside this listed file set. A caller is expected to select a rule from the table and clamp or choose frequencies using `lowest_freq`, `max_freq_at_vmin`, and `highest_freq`.

## Dependencies
It includes only `<linux/kernel.h>` for kernel types/macros. The run-mode field semantically depends on AtomISP run-mode constants used elsewhere.

## Integration Points
`struct atomisp_device` in `atomisp_internal.h` contains `const struct atomisp_dfs_config *dfs`, and stream start/stop code in `atomisp_ioctl.c` calls frequency-scaling logic that uses this configuration indirectly.

## Risks
The structures carry raw table pointers and sizes, so a mismatched size or missing sentinel discipline in users can cause out-of-bounds reads. Frequency values must match hardware and power constraints; wrong tables can cause performance problems, over-clocking, or under-clocking during high-resolution streaming.

## Test/Build Signals
Build success verifies the declaration is visible to DFS implementation files. Runtime signals include successful transition to AUTO mode on stream-on and LOW mode on stream-off, plus stable frame delivery under high-resolution/high-FPS workloads.
