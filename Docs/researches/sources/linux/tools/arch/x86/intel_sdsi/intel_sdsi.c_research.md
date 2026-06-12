# Research: sources/linux/tools/arch/x86/intel_sdsi/intel_sdsi.c

## Purpose
`intel_sdsi.c` implements a command-line tool for Intel On Demand/SDSi devices. It lists devices, reads socket registers, displays state and metering certificates, and provisions AKC or CAP payloads through sysfs.

## Important APIs/Data Structures
- `struct sdsi_regs` mirrors the binary `registers` sysfs file for GUID v1 and v2 layouts.
- Certificate structs include `state_certificate`, `license_key_info`, `license_blob_content`, `bundle_encoding`, `meter_certificate`, and `bundle_encoding_counter`.
- `struct sdsi_dev` carries device registers, state certificate header storage, sysfs name/path, and GUID.
- Commands are represented by `enum command`.
- Key functions include `sdsi_list_devices()`, `sdsi_update_registers()`, `sdsi_read_reg()`, `sdsi_meter_cert_show()`, `sdsi_state_cert_show()`, `sdsi_provision_*()`, `sdsi_create_dev()`, and `main()`.

## Control Flow
`main()` parses options with `getopt_long_only()`. `--list` scans the auxiliary bus directory and exits. Device-specific commands create an `sdsi_dev`, read its GUID, switch on the requested command, and then free the device. Register and certificate display paths first call `sdsi_update_registers()`, validate feature availability, read the relevant sysfs file, cast the binary buffer to protocol structs, and print decoded fields. Provisioning paths validate feature state and failure counters before writing a supplied binary payload to `provision_akc` or `provision_cap`.

## Dependencies
- Uses libc file, directory, path, getopt, and allocation APIs.
- Runtime depends on `/sys/bus/auxiliary/devices/intel_vsec.sdsi.*` and files such as `guid`, `registers`, `state_certificate`, `meter_certificate`, `meter_current`, `provision_akc`, and `provision_cap`.
- Binary layouts are tied to Intel SDSi/On Demand OS-interface definitions.

## Integration Points
- Built by the adjacent Makefile as `intel_sdsi`.
- Integrates with the kernel `intel_vsec.sdsi` auxiliary device sysfs ABI.
- Administrative provisioning workflows feed signed binary payloads into the sysfs provision files.

## Risks
- The code casts fixed-size buffers to packed protocol structs; malformed or short sysfs data can lead to incorrect parsing if bounds assumptions drift.
- Provisioning writes are security-sensitive and can consume limited NVRAM update attempts.
- `chdir()` changes process-global state, which is acceptable for this single-threaded tool but fragile if reused as a library.
- Some output strings contain typos, and feature names are decoded through endian-sensitive byte reversal.

## Test/Build Signals
- `make -C sources/linux/tools/arch/x86/intel_sdsi` should compile with `-O2 -Wall -Wextra`.
- Unit-style tests can mock a sysfs directory tree to exercise parsing, missing files, invalid GUIDs, and certificate bounds.
- Real runtime validation requires supported Intel hardware and careful non-destructive testing for provisioning paths.
