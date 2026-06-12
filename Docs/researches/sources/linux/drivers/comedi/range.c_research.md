# Research: sources/linux/drivers/comedi/range.c

## Purpose
This file provides common Comedi range-table definitions and the central helpers for range-info ioctl handling and channel-list validation. It is core shared infrastructure rather than a board-specific driver.

## Important APIs/data structures
- Exported constant range tables such as `range_bipolar10`, `range_unipolar10`, `range_4_20mA`, and `range_unknown`.
- `do_rangeinfo_ioctl()` resolves a requested subdevice/channel range table and copies `struct comedi_krange` entries to user space.
- `comedi_check_chanlist()` validates each packed chanspec in a chanlist against subdevice channel count and range-table length.

## Control flow
`do_rangeinfo_ioctl()` decodes the subdevice and channel from `it->range_type`, verifies that the device is attached, resolves either `s->range_table` or `s->range_table_list[chan]`, checks that the requested encoded range length matches the actual table length, and then performs `copy_to_user()`. `comedi_check_chanlist()` iterates every chanspec, extracts the channel and range index, computes the effective range-table length for that channel, and fails fast with `-EINVAL` plus a warning if any entry is out of bounds.

## Dependencies
- Depends on Comedi core structures and macros from `comedidev.h` and `comedi_internal.h`.
- Uses `copy_to_user()` and therefore participates directly in ioctl/user-pointer handling.
- Uses kernel logging through `dev_dbg()` and `dev_warn()`.

## Integration points
- Exports multiple standard range tables for use by many unrelated Comedi drivers.
- `do_rangeinfo_ioctl()` is part of the Comedi ioctl path.
- `comedi_check_chanlist()` is a foundational validator used by drivers and helper libraries such as `kcomedilib_main.c`.

## Risks
- Range resolution assumes the caller-provided `range_type` length field matches the actual table exactly; mismatches are rejected even if the rest of the request is otherwise sensible.
- `range_table_list` access depends on `chan < s->n_chan`; drivers with inconsistent per-channel range-table metadata will fail validation here.
- Because `copy_to_user()` is the last step, attach-state or metadata issues surface as ioctl failures rather than delayed runtime problems.

## Test/build signals
- Build signals: the file exports common symbols used widely across Comedi drivers.
- Runtime positive signals: valid range-info requests return 0 and valid chanlists pass without warnings.
- Runtime failure signals: invalid subdevice/channel/range combinations return `-EINVAL`; bad user buffers return `-EFAULT`; invalid chanlists emit `dev_warn()`.
