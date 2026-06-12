# Research: sources/libtool/build-aux/git-hooks/commit-msg

## Purpose
This sample Git `commit-msg` hook validates commit trailers used by the libtool workflow, focusing on duplicate or malformed `Co-authored-by:` lines and correctness of `Copyright-paperwork-exempt:` markers.

## Important APIs/data structures
- `fn_error()`: formats multi-line error output with aligned prefixes.
- `fn_re_edit()`: pauses for user input and reopens the commit message in `$EDITOR` or `vi`.
- `fn_rewrite()`: injects validation errors back into the commit message file as comment lines.
- `fn_check_msg()`: the main validator, operating on the exported `log_file`.
- Regular-expression variables `CAB_re`, `CPR_re`, and `email_re`.

## Control flow
The script receives the commit message path as `$1`, exports it, and enters an infinite validation loop. `fn_check_msg` scans the file for duplicate `Co-authored-by` lines, malformed email addresses, multiple `Copyright-paperwork-exempt` trailers, redundant `No` trailers, and non-`Yes` values. If validation succeeds, the loop breaks and Git accepts the commit. On failure, the script rewrites the message file with comment-prefixed diagnostics, asks the user to edit again, and revalidates after the editor returns.

## Dependencies
- Shell utilities: `grep`, `sort`, `uniq`, `wc`, `expr`, `cat`, and `sed`.
- Interactive terminal and editor for the repair loop.
- Git hook environment supplying the path to the temporary commit message file.

## Integration points
- Installed under `.git/hooks/commit-msg` or referenced from hook setup automation.
- Enforces trailer conventions expected by project maintainers and release/legal processes.

## Risks
- `return_status` is modified inside a pipeline-fed `while read` loop, which is shell-dependent and may not propagate on shells that spawn a subshell for the loop body.
- Validation is trailer-string based, not parser based, so unusual whitespace or multiline trailers may evade or confuse checks.
- The hook is interactive; it is unsuitable for unattended commits unless adapted.

## Test/build signals
- Hook exit status gates `git commit`.
- Error messages written both to stderr and back into the commit message provide direct feedback on policy violations.
