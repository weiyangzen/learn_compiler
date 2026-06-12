# Research: sources/linux/tools/testing/selftests/net/packetdrill/set_sysctls.py

## Purpose
This Python helper lets packetdrill scripts temporarily set procfs sysctl files while generating a restore script tied to the `PACKETDRILL_PID` environment value.

## Important APIs/Data Structures
The main data structure is the restore shell script path `/tmp/sysctl_restore_${PACKETDRILL_PID}.sh`. Each command-line argument is parsed as `<proc-file>=<val>`.

## Control Flow
The script opens the restore file, writes a `#!/bin/bash` header, iterates arguments, reads each current proc-file value with `cat`, writes a corresponding restore `echo`, sets the new value with `os.system`, then marks the restore script executable.

## Dependencies
It depends on Python 3, `PACKETDRILL_PID`, readable/writable procfs paths, `cat`, shell `echo`, and permission to change the sysctls.

## Integration Points
Packetdrill `.pkt` files can call this helper during setup and later run the generated `/tmp/sysctl_restore_${PPID}.sh` to restore state.

## Risks
Argument parsing splits on every `=`, so values containing `=` are not supported. It uses shell command construction for writes and does not quote proc paths beyond the simple expected selftest inputs.

## Test/Build Signals
Good signals are the generated executable restore script and changed proc-file values. Failures appear as Python exceptions, subprocess errors, or later packetdrill behavior if restoration is missing.
