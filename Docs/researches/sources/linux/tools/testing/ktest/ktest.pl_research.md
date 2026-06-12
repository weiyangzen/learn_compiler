# Research: sources/linux/tools/testing/ktest/ktest.pl

## Purpose
`ktest.pl` is a Perl automation harness for kernel build, install, boot, test, bisect, config-bisect, patch-check, warning-file, and minimal-config workflows. It reads `ktest.conf`-style test definitions and repeatedly drives a local kernel tree plus a target machine over SSH, reboot mechanisms, and console monitoring.

## Important APIs/data structures
The script is organized around global option state. `%default` holds defaults such as `TEST_TYPE`, `BUILD_TYPE`, reboot policy, SSH/SCP templates, timeouts, and mail policy. `%option_map` maps config option names to scalar references used by each test iteration. `%variable`, `%force_config`, `%evals`, `%repeat_tests`, `%repeats`, and command-line override arrays support config substitution, forced Kconfig fragments, conditional/evaluated options, repeated tests, and `-D` overrides.

Major subroutines include config readers (`read_config()`, `__read_config()`, `process_variables()`, `process_if()`, `process_evals()`), command/log helpers (`run_command()`, `logit()`, `doprint()`), target operations (`run_ssh()`, `run_scp()`, `reboot_to()`, `install()`, `start_monitor()`), build/config helpers (`build()`, `make_oldconfig()`, `load_force_config()`, `apply_min_config()`), test execution (`do_run_test()`), git workflows (`bisect()`, `run_bisect()`, `config_bisect()`, `patchcheck()`), and completion hooks (`run_post_ktest()`, `send_email()`, `success()`, `fail()`, `dodie()`).

## Control flow
Startup parses `-D`, `--dry-run`, `-h`, and an optional config filename. If the config does not exist, it prompts for initial settings and writes a starter file. It then reads and resolves the config, opens the optional log, prints the test preamble, installs a SIGINT cancellation handler, and loops from test 1 through `NUM_TESTS`.

For each test, it resolves the mapped options, prepares build/output/tmp directories, runs optional pre hooks, handles add-on configs and checkout, and dispatches by `TEST_TYPE`. Special types call `bisect()`, `config_bisect()`, `patchcheck()`, `make_min_config()`, or `make_warnings_file()` directly. Normal tests build unless `BUILD_TYPE=nobuild`, optionally install and boot the target, optionally run `TEST`, monitor the console for success/failure/crash lines, then record timing and success. After all tests, it runs final post hooks and optional poweroff/reboot-to-good handling, prints the success count, and sends completion mail if configured.

## Dependencies
Uses Perl modules `IPC::Open2`, `Fcntl`, `File::Path`, `File::Copy`, `FileHandle`, `FindBin`, and `IO::Handle`. Runtime dependencies include `make`, `git`, SSH/SCP, target reboot or power controls, GRUB/syslinux tooling depending on `REBOOT_TYPE`, optional `config-bisect.pl`, optional mailers, and console access commands configured by the user.

## Integration points
Integrates with kernel source trees through `BUILD_DIR`, `OUTPUT_DIR`, `.config`, `localversion`, and make targets. Integrates with target systems through `SSH_EXEC`, `SCP_TO_TARGET`, `REBOOT`, `POWER_CYCLE`, GRUB/syslinux selectors, and console monitor commands. Git integration drives `git checkout`, `git bisect`, `git cherry`, and patch application workflows. Logging integrates with `LOG_FILE`, per-machine build/test/dmesg logs, saved success/failure logs, and optional email notifications.

## Risks
The script is highly stateful: many routines read and mutate globals, so option ordering and per-test overrides matter. `run_command()` executes shell strings from config, which is flexible but unsafe for untrusted input. Reboot and console logic is environment-specific and can leave targets in a bad kernel unless `SWITCH_TO_GOOD` or reboot-to-good paths work. Config-bisect and minconfig flows rewrite `.config` aggressively. The monitor/test loop detects crashes from console text patterns such as call traces and kernel panic lines, so false positives and missed failures are possible.

## Test/build signals
Primary signals are command exit codes, build log warning/error scans, console monitor success lines, `TEST` command exit status, detected panic/call-trace text, timing summaries, saved logs, and final `N of NUM_TESTS tests were successful` output. Dry-run mode (`--dry-run`) is the safest validation path for resolved options without executing builds or target operations.
