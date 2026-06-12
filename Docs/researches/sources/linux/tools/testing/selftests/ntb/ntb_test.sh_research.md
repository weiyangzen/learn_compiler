# Research: sources/linux/tools/testing/selftests/ntb/ntb_test.sh

## Purpose
Runs functional and performance tests for a pair of Non-Transparent Bridge endpoints, either on one host or across two hosts via SSH.

## Important APIs/Data Structures
The script is organized around debugfs paths under `$DEBUGFS/ntb_tool`, `ntb_pingpong`, `ntb_msi_test`, and `ntb_perf`. Main helpers include `_modprobe()`, `read_file()`, `write_file()`, `check_file()`, `find_pidx()`, and test functions for ports, links, doorbells, scratchpads, messages, memory windows, ping-pong, MSI, and perf.

## Control Flow
Argument parsing selects local/remote devices, remote host, memory-window size, perf order, DMA mode, listing, and cleanup behavior. The script loads modules, discovers peer indices, runs `ntb_tool` subtests, then ping-pong, optional MSI, and perf tests, removing modules during cleanup unless disabled.

## Dependencies
Requires root, loaded or loadable NTB kernel modules, debugfs, `/sys/bus/ntb/devices`, local or remote shell access, SSH for remote hosts, `dd`, `cmp`, and sysfs/debugfs files exposed by NTB test modules.

## Integration Points
Acts as the kselftest runner for NTB hardware validation and coordinates kernel test modules through their debugfs control files.

## Risks
The test mutates link state, module state, memory windows, and remote devices. It assumes matching local/remote endpoints and can fail or hang if debugfs files do not appear as expected. Cleanup is best-effort and may be disabled with `-C`.

## Test/Build Signals
Successful sections print `Passed` for each NTB capability. Listing mode prints device IDs. Failures exit nonzero with a message naming the mismatched doorbell, scratchpad, message, memory window, interrupt, or link condition.
