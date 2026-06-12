# Research: sources/linux/tools/testing/selftests/arm64/fp/vec-syscfg.c

## Purpose
Validates SVE and SME vector-length system configuration through `/proc/sys/abi/*_default_vector_length`, `prctl()`, child inheritance, exec-on-next-use flags, and cross-feature interaction.

## Important APIs/Data Structures
`struct vec_data` describes each vector type: auxv HWCAP, RDVL helper, prctl get/set operations, default-VL sysctl path, and discovered min/default/max VLs. Test callbacks include `proc_read_default`, `proc_write_min`, `proc_write_max`, `prctl_get`, `prctl_set_same`, `prctl_set`, `prctl_set_no_child`, `prctl_set_for_child`, `prctl_set_onexec`, `prctl_set_all_vqs`, and `change_sve_with_za`.

## Control Flow
`main()` plans tests for SVE and SME plus all-type interaction cases. For each supported vector type, it first reads and writes default sysctl values to discover min/max/default state, then exercises prctl behavior in the current process and children. Child checks either fork/exec `rdvl-sve` or `rdvl-sme` and parse stdout. If both SVE and SME exist, it enables streaming/ZA state, changes SVE VL, spins, stops SME, and restores the default.

## Dependencies
Depends on writable proc sysctl nodes, `rdvl.h`/`rdvl.S`, helper binaries `./rdvl-sve` and `./rdvl-sme`, auxv HWCAPs, `asm/sigcontext.h`, and `kselftest.h`.

## Integration Points
Bridges kernel sysctl defaults with process-local prctl behavior and exec inheritance. It is one of the main consumers of the RDVL helper files.

## Risks
Writing global `/proc/sys/abi` defaults can affect concurrently running processes and requires permission. The first three tests populate `default_vl`, `min_vl`, and `max_vl`; later tests depend on that order. The SME interaction test has a TODO for full ZA preservation verification.

## Test/Build Signals
Uses kselftest plan/results and exits pass through `ksft_exit_pass()`. Failures often indicate permission problems, missing helper binaries, unsupported hardware, or kernel vector-length ABI regressions.
