# Research: sources/linux/scripts/Makefile.warn

## Purpose
`Makefile.warn` defines the kernel's default and opt-in warning policy for C, CPP, assembler, linker, user, host, and Rust builds.

## Important APIs/data structures
It appends to `KBUILD_CFLAGS`, `KBUILD_CPPFLAGS`, `KBUILD_AFLAGS`, `KBUILD_LDFLAGS`, `KBUILD_USERCFLAGS`, `KBUILD_USERLDFLAGS`, `KBUILD_RUSTFLAGS`, and host equivalents. It keys behavior off `KBUILD_EXTRA_WARN`, `CONFIG_WERROR`, compiler family, and compiler version helpers.

## Control flow
The file adds always-on warnings and errors, handles compiler-specific suppressions, adds frame-size warning policy, then processes `W=1`, `W=2`, `W=3`, and `W=e` groups. Enabled groups add stricter diagnostics; disabled groups suppress noisy defaults.

## Dependencies
It depends on `Makefile.compiler` helpers such as `cc-option`, `gcc-min-version`, and `clang-min-version`, plus compiler support for each warning flag.

## Integration points
Included by top-level build configuration so warning policy reaches kernel, user sample, host tool, and Rust invocations.

## Risks
Warning flags vary by compiler and version. Turning warnings into errors for host tools can disrupt bootstrap steps, so this file only applies host `-Werror` after initial Kconfig stage.

## Test/build signals
`W=`, `W=1`, `W=2`, `W=3`, `W=e`, and `CONFIG_WERROR` builds should show the expected additional or suppressed diagnostics and fatal-warning flags.
