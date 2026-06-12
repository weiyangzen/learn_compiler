# Research: sources/linux/tools/bpf/bpftool/main.c

## Purpose
`main.c` is bpftool's process entry point and top-level command dispatcher. It owns global option state, JSON writer setup/teardown, version reporting, batch-file execution, shared command selection, prefix matching, and basic hex formatting.

## Important APIs/Data Structures
- Global state: `bin_name`, `json_wtr`, `json_output`, `pretty_output`, `show_pinned`, `block_mount`, `verifier_logs`, `relaxed_maps`, `use_loader`, `base_btf`, `refs_table`, `sign_progs`, `private_key_path`, and `cert_path`.
- `commands[]` maps top-level object names to `do_*` functions.
- `cmd_select()` implements prefix-based command dispatch and records the active help callback for `usage()`.
- `do_version()` reports bpftool/libbpf versions and compiled features.
- `do_batch()` parses and executes command lines from a file or stdin.
- `make_args()` tokenizes batch lines with simple single/double quote handling.

## Control Flow
`main()` initializes defaults, parses long and short options, creates and configures the JSON writer for `-j/-p`, sets global feature flags, parses base BTF if requested, validates signing arguments, then either prints version or dispatches the remaining argv through `cmd_select()`. Before exit it destroys the JSON writer and frees base BTF.

`cmd_select()` records help context, selects the first command for empty argc when available, matches abbreviations through `is_prefix()`, rejects unsupported bootstrap-mode commands with NULL functions, and falls back to help on unknown input. `do_batch()` opens the batch file, strips comments, merges backslash-continuation lines, tokenizes, optionally wraps each command and output in JSON, and runs each line through the same top-level dispatcher.

## Dependencies
The file depends on getopt, libbpf version/print/BTF APIs, JSON writer APIs, and command entry points declared in `main.h`. Feature macros such as `HAVE_LIBBFD_SUPPORT`, `HAVE_LLVM_SUPPORT`, `BPFTOOL_WITHOUT_SKELETONS`, and `BPFTOOL_WITHOUT_CRYPTO` affect version output.

## Integration Points
Every listed command file plugs into `commands[]` through `do_feature`, `do_gen`, `do_iter`, `do_link`, and `do_map`. `common.c` reads global flags set here for error formatting, bpffs mounting, and verifier logging. `gen.c` consumes loader/signing/base-BTF globals parsed by `main()`.

## Risks
Prefix matching can be ambiguous at deeper command layers unless callers use `detect_common_prefix()` where needed. Batch parsing is intentionally simple and does not implement shell escapes beyond quote grouping and backslash line continuation. JSON batch mode nests arbitrary command output under an `"output"` property, so commands must emit exactly one valid JSON value. Signing argument validation is global, so unrelated commands fail if `-i/-k` are supplied without `--sign`.

## Test/Build Signals
Build signals are successful linkage of all `do_*` command symbols, including weak stubs for bootstrap mode. Runtime signals include `bpftool help`, `bpftool version`, `bpftool -j -p version`, top-level command abbreviation behavior, `bpftool batch file <path>`, batch from stdin, invalid option handling, `--base-btf`, `--use-loader`, and signing argument validation.
