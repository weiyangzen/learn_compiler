# Research: sources/llvm-project/libcxx/utils/qemu_baremetal.py

## Purpose
Acts as a libc++ test executor for bare-metal targets by replacing the current process with a QEMU system-mode command.

## Important APIs/Data Structures
The script has a single `main()` CLI accepting `--qemu`, optional CPU/machine/QEMU arguments, semihosting toggles, `--execdir`, a test binary, and test arguments. It builds `qemu_commandline` as a list suitable for `os.execvp`.

## Control Flow
It validates that the QEMU binary is discoverable and that the test binary exists. It constructs QEMU chardev, monitor, serial, machine, loader, and nographic flags. With semihosting enabled, it encodes the test binary and arguments in `-semihosting-config`; otherwise it rejects non-empty test arguments.

## Dependencies
Uses Python `argparse`, `os`, `sys`, and `shutil`. Runtime depends on QEMU system emulation and target semihosting support, commonly through picolibc.

## Integration Points
Can be selected through the libc++ lit executor substitution. It receives the same `--execdir` shape as `run.py` and `ssh.py`.

## Risks
Arguments are concatenated into the semihosting config without escaping comma-sensitive values. `--execdir` is accepted but not used. `os.execvp` means failures after replacement are QEMU-level failures.

## Test/Build Signals
Configuration failures exit with messages. Successful setup has no Python child process; test status is QEMU's exit behavior.
