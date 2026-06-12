# Research: sources/linux/scripts/checkversion.pl

## Purpose

`checkversion.pl` scans source files for correct use of `<linux/version.h>`. It reports files that use Linux version macros without including the header, and files that include the header without using any of the expected version macros.

The script is a lightweight source scanner. It strips comments and strings enough to avoid most false matches, then looks for include directives and version macro tokens.

## Important APIs/Data Structures

- CLI input: every argument is treated as a file path to scan.
- Skipped files: `include/generated/uapi/linux/version.h` and `usr/include/linux/version.h` are ignored.
- Per-file state:
  - `$fInComment` tracks multi-line C block comments.
  - `$fInString` tracks multi-line string literals.
  - `$fUseVersion` records whether a version macro was seen.
  - `$iLinuxVersion` records the line number of a `linux/version.h` include.
- Include detection:
  - quoted form: `#include "linux/version.h"`
  - angle form: `#include <linux/version.h>`
- Macro use detection:
  - `LINUX_VERSION_CODE`
  - `KERNEL_VERSION` when preceded by a non-word character
  - `LINUX_VERSION_MAJOR`
  - `LINUX_VERSION_PATCHLEVEL`
  - `LINUX_VERSION_SUBLEVEL`
- Output format:
  - missing include: `<file>: <line>: need linux/version.h`
  - unnecessary include: `<file>: <line> linux/version.h not needed.`

## Control Flow

For each file argument, the script skips generated/exported version headers, opens the file, and initializes scanning state.

Each line is processed in order. Active block comments are removed first; if a comment continues across the line, scanning moves to the next input line. Preprocessor include directives are checked once before string stripping to catch quoted includes. Then strings are stripped, preserving multi-line string state. After string stripping, preprocessor include directives are checked again for angle-bracket includes.

The remaining line is searched for recognized version macro usage. If a macro is found after the include has already been seen, the loop exits early because the file is known to be valid for the script's purpose.

After scanning, the script reports either missing include or unnecessary include. A disabled `$debugging` path can print OK cases.

## Dependencies

- Perl with `strict`.
- File paths passed on the command line must be readable.
- The scanner assumes C-like block comments, double-quoted strings, and preprocessor directives.
- Kernel integration supplies file lists externally; the script itself does not recurse directories.

## Integration Points

- The top-level kernel `Makefile` has a target path that pipes selected source files through `xargs $(PERL) -w $(srctree)/scripts/checkversion.pl`.
- It is intended as a maintenance check for header hygiene around `linux/version.h`.
- Output is plain text suitable for build logs or manual cleanup.

## Risks

- Parsing is regex-based and only approximates C preprocessing. Escaped quotes, unusual macro-generated includes, conditional includes, or nonstandard formatting may fool it.
- It only recognizes a fixed set of version macros; new macros from the same header would require updating the script.
- The missing-include report line uses the current Perl input line number when scanning ends, not necessarily the exact first-use line in all cases.
- Early exit after finding a macro with an include means it does not continue looking for other unrelated issues in the same file.
- It does not evaluate conditional compilation, so includes or macro uses in inactive branches are still counted.

## Test/Build Signals

- No output for a scanned file means either no version include/use relationship issue was detected or the file was skipped.
- `need linux/version.h` indicates a recognized macro use without a matching include.
- `linux/version.h not needed` indicates a matching include without recognized macro use.
- Build integration through the kernel `Makefile` can run the script over many files and surface output in standard logs.
