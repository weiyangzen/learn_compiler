# Research: sources/linux/scripts/check_extable.sh

## Purpose

`check_extable.sh` validates that relocations in an object's `__ex_table` section point only to expected executable sections, warning or failing on suspicious exception-table targets.

## Important APIs and Data Structures

- Input is one object file path.
- `white_list=.text,.fixup` defines acceptable relocation target sections.
- `suspicious_relocs` is derived from `objdump -rj __ex_table`.
- Diagnostic helpers include `find_symbol_and_offset_from_reloc()`, `find_section_offset_from_symbol()`, `find_alt_replacement_target()`, `is_executable_section()`, and relocation handlers.

## Control Flow

The script first verifies the file is ELF and has a `__ex_table` section; otherwise it exits successfully. It extracts relocation targets not matching the whitelist. For each suspicious relocation, `diagnose()` resolves the symbol/section and offset, skips targets that resolve back into whitelisted sections, handles `.altinstr_replacement` specially by finding the real replacement target, and otherwise warns for executable sections or errors for non-executable sections. A detected error causes exit one.

## Dependencies

It depends on Bash, `file`, `objdump`, `grep`, `awk`, `sed`, `head`, `tail`, `addr2line`, and object files with enough symbol/debug information for useful diagnostics.

## Integration Points

kbuild or architecture checks can run it on object files to catch invalid exception table entries before link or runtime. It is especially relevant for faulting instruction fixups and alternative instruction replacement sections.

## Risks

The script uses shell `eval` on parsed tool output, so malformed symbol names could be risky in adversarial inputs. Whitelist changes are policy-sensitive: adding executable sections may be legitimate, but over-broad whitelists can hide bugs. Without debug info, diagnostics are less actionable.

## Test and Build Signals

Signals include exit zero for objects without `__ex_table` or with only whitelisted targets, warnings for unknown executable sections, errors for non-executable targets, and helpful `addr2line` output when debug info is present.
