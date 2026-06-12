# Research: sources/linux/security/apparmor/include/apparmor.h

## Purpose

`include/apparmor.h` provides core AppArmor-wide class identifiers and declarations for global runtime tunables. It is a small shared header included by multiple AppArmor implementation files.

## Important APIs and Data Structures

- `AA_CLASS_*` constants define policy database mediation classes such as file, capability, rlimits, domain, mount, ptrace, signal, net, label, posix mqueue, module, display LSM, namespace, io_uring, X, and dbus.
- `AA_CLASS_LAST` marks the highest class value and includes a note that label mediation storage must change if classes exceed 63.
- Global tunables include `aa_g_audit`, `aa_g_audit_header`, `aa_g_debug`, `aa_g_hash_policy`, `aa_g_export_binary`, `aa_g_rawdata_compression_level`, `aa_g_lock_policy`, `aa_g_logsyscall`, `aa_g_paranoid_load`, and `aa_g_path_max`.
- Compression-level macros map to zstd min/max/default when raw binary policy export is compiled in, otherwise all are 0.

## Control Flow

The header has no runtime control flow. Preprocessor conditionals select compression-level definitions based on `CONFIG_SECURITY_APPARMOR_EXPORT_BINARY`.

## Dependencies

It depends on Linux integer types and on `enum audit_mode` being visible through including contexts. When export-binary support is enabled, the compression macros assume zstd helpers and `ZSTD_CLEVEL_DEFAULT` are available through relevant compile units.

## Integration Points

Class constants are used across policy matching, audit formatting, file/network/domain mediation, and apparmorfs query handling. The global tunables are set from module or boot parameters elsewhere and read by auditing, hashing, policy loading, raw data export, and path handling code.

## Risks

Class values are ABI-sensitive because policy databases and userspace tooling encode them. Reordering or renumbering classes can break loaded policy. The `AA_CLASS_LAST` limit affects label mediation bit storage. Runtime tunables influence security behavior, so defaults and Kconfig interactions must be kept consistent.

## Test and Build Signals

Signals include successful compilation across AppArmor files, policy loading with current class numbers, audit class names matching class IDs, apparmorfs feature/query behavior for these classes, and compression-level files reporting nonzero values only when binary export is enabled.
