# Research: sources/linux/tools/testing/selftests/powerpc/papr_sysparm/papr_sysparm.c

## Purpose
Tests the `/dev/papr-sysparm` character device ioctl API for getting and setting selected PAPR system parameters and error cases.

## Important APIs/Data Structures
Defines `DEVPATH`, test functions `open_close()`, `get_splpar()`, `get_bad_parameter()`, `check_efault_common()`, `check_efault_get()`, `check_efault_set()`, `set_hmc0()`, `set_with_ro_fd()`, and `main()`.

## Control Flow
The program opens the device, performs valid get operations, deliberately sends invalid parameter and bad-address requests, tests set behavior including read-only fd handling, and reports each result through the harness.

## Dependencies
Uses `asm/papr-sysparm.h`, ioctl/open/unistd/errno APIs, and `utils.h`.

## Integration Points
Built by its Makefile with shared harness utilities; exercises a specific PAPR device ABI.

## Risks
Firmware/platform policy may make some parameters unavailable or read-only. EFault tests must pass invalid pointers carefully to avoid undefined user-space behavior beyond the ioctl boundary.

## Test/Build Signals
Runtime pass means valid ioctls succeed and invalid/bad-access cases return the expected errno values.
