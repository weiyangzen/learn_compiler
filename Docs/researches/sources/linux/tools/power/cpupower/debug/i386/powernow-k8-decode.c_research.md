# Research: sources/linux/tools/power/cpupower/debug/i386/powernow-k8-decode.c

## Purpose

`powernow-k8-decode.c` reads AMD PowerNow K8 FID/VID MSR state and prints the current estimated frequency and voltage.

## Important APIs and Data Structures

Important constants are `MCPU`, `MSR_FIDVID_STATUS`, `MSR_S_HI_CURRENT_VID`, and `MSR_S_LO_CURRENT_FID`. Helpers include `get_fidvid()`, `find_freq_from_fid()`, `find_millivolts_from_vid()`, and `main()`.

## Control Flow

The program selects CPU0 or a user-provided CPU, opens `/dev/cpu/N/msr`, seeks to the FID/VID status MSR, reads 64 bits, masks current FID and VID, converts them to MHz and millivolts, and prints the result.

## Dependencies

It depends on the msr kernel driver, `/dev/cpu/*/msr`, root privileges, and AMD K8-compatible MSR semantics.

## Integration Points

It is built by both i386 and x86_64 debug Makefiles as a standalone legacy cpufreq diagnostic.

## Risks

The CPU bound is fixed at 32. Conversion formulas are specific to K8-era hardware and should not be reused for newer AMD platforms.

## Test and Build Signals

Signals include successful compile, expected failure without msr access, and plausible MHz/mV output on supported hardware.
