# Research: sources/linux/security/tomoyo/Makefile

## Purpose

`Makefile` defines how the TOMOYO security module objects and built-in policy header are built. It lists the TOMOYO object files included in the security build, enables context analysis, and generates `builtin-policy.h` from policy configuration fragments.

## Important APIs and Data Structures

- `CONTEXT_ANALYSIS := y` enables the kernel build's context analysis mode for this directory.
- `obj-y` lists the TOMOYO implementation objects: `audit.o`, `common.o`, `condition.o`, `domain.o`, `environ.o`, `file.o`, `gc.o`, `group.o`, `load_policy.o`, `memory.o`, `mount.o`, `network.o`, `realpath.o`, `securityfs_if.o`, `tomoyo.o`, and `util.o`.
- `targets += builtin-policy.h` declares the generated header as a build target.
- `quiet_cmd_policy` and `cmd_policy` generate static `__initdata` C strings for `profile`, `exception_policy`, `domain_policy`, `manager`, and `stat`.
- `$(obj)/builtin-policy.h` depends on policy files under `$(obj)/policy/*.conf` and defaults under `$(src)/policy/*.conf.default`.
- `$(obj)/common.o: $(obj)/builtin-policy.h` is active unless `CONFIG_SECURITY_TOMOYO_INSECURE_BUILTIN_SETTING` is set.

## Control Flow

During the build, TOMOYO's listed C files are compiled into objects through `obj-y`. If built-in policy generation is active, the `builtin-policy.h` rule scans for generated or default policy config files. For each expected policy type, it emits a static character array named `tomoyo_builtin_<name>[] __initdata`, escapes backslashes and double quotes, appends newline escapes, and falls back to `/dev/null` when no source file exists.

`common.o` depends on the generated header in normal builds, ensuring built-in policy strings are produced before code that includes or consumes them is compiled. In insecure fuzzing configuration, this dependency is skipped, matching the Kconfig option's purpose of forcing minimal built-in policy behavior.

## Dependencies

- Kernel kbuild variables and helper functions such as `$(call if_changed,policy)`, `$(obj)`, `$(src)`, `FORCE`, `wildcard`, and `filter`.
- TOMOYO policy source files in `policy/*.conf` or `policy/*.conf.default`.
- `CONFIG_SECURITY_TOMOYO_INSECURE_BUILTIN_SETTING` controls whether `common.o` is forced to depend on the generated header.
- The listed object files rely on TOMOYO headers and the broader kernel security build environment.

## Integration Points

- Integrated by the parent security build when TOMOYO is selected.
- Feeds generated built-in policy data to TOMOYO common code.
- Mirrors `Kconfig`'s insecure built-in setting by conditionally removing the normal generated-policy dependency.
- The object list determines which TOMOYO subsystems are linked: audit, policy parsing, domain management, file/mount/network checks, realpath handling, securityfs interface, memory management, garbage collection, and utilities.

## Risks

- Policy generation uses shell, `printf`, and `sed`; escaping must remain correct or generated C strings may be malformed.
- Missing policy files silently become empty strings through `/dev/null`, which is expected but can hide packaging mistakes.
- Changing object order or omitting an object can produce link failures or subtler missing-security-hook behavior.
- Skipping `builtin-policy.h` under insecure fuzzing is intentional, but using that config outside fuzzing weakens normal policy behavior.

## Test and Build Signals

- Build output should show a `POLICY builtin-policy.h` step when the generated header changes.
- `common.o` should rebuild after policy file changes in normal configurations.
- The generated header should contain five static arrays for `profile`, `exception_policy`, `domain_policy`, `manager`, and `stat`.
- Full TOMOYO builds should link all objects in `obj-y` without unresolved symbols; insecure fuzzing builds should compile without relying on generated built-in policy data.
