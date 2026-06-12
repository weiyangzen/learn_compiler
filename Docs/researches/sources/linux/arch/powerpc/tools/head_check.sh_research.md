# Research: sources/linux/arch/powerpc/tools/head_check.sh

## Purpose
This post-link check protects the fixed-location 64-bit PowerPC head/entry region from unintended linker branch stubs that would shift critical low-level code and potentially break boot or exception entry.

## Important APIs/data structures
- Inputs:
  - path to `nm`
  - path to `vmlinux`
- Temporary file:
  - `.tmp_symbols.txt`
- Verified symbols:
  - `_stext`
  - `start_first_256B`
  - `text_start`
  - `start_text`
- Error guidance mentions `LD_HEAD_STUB_CATCH`.

## Control flow
- Extracts the relevant symbol addresses from `nm` into a temporary file.
- Ensures `start_first_256B` equals the VMA of `_stext`.
- Reconstructs the expected relocated `text_start` address and ensures `start_text` matches it.
- Emits explicit failure messages and exits nonzero on either mismatch.
- Removes the temporary symbol file on success.

## Dependencies
- `nm`, `grep`, `cut`, `sed`, shell string manipulation.
- Assumes linker symbols and fixed head layout conventions used by 64-bit powerpc boot code.

## Integration points
- Acts as a build guard for head/exception assembly layout.
- References the workaround knob `LD_HEAD_STUB_CATCH`, tying it to linker-script configuration.

## Risks
- The temporary file is only removed on the success path.
- Address reconstruction with `cut -d'0' -f1` and `sed` is layout-specific and somewhat brittle.
- It detects displacement after the fact rather than identifying the exact offending branch; debugging still requires manual disassembly as documented in comments.

## Test/build signals
- Pass signal: exits `0` after removing `.tmp_symbols.txt`.
- Fail signal: prints ERROR lines explaining head layout mismatch and likely linker-stub causes.
