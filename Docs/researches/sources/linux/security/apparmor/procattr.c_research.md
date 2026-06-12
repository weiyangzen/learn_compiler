# Research: sources/linux/security/apparmor/procattr.c

## Purpose
`procattr.c` implements AppArmor support for `/proc/<pid>/attr/` interactions. It formats a task label for procattr reads and parses procattr writes used for `change_hat`.

## Important APIs/Data Structures
- `aa_getprocattr()` renders an AppArmor label into a newly allocated string, optionally newline-terminated.
- `aa_setprocattr_changehat()` parses the procattr change-hat payload and calls `aa_change_hat()`.
- `split_token_from_name()` parses the `<token>^<name>` input format and returns the hat-name region.
- The hat vector is a fixed local array of 16 names.

## Control Flow
`aa_getprocattr()` obtains the current AppArmor namespace, verifies that the target label namespace is visible, sizes the output using `aa_label_snxprint()`, allocates a buffer, prints the label with mode and subnamespace visibility flags, optionally appends a newline, and drops the namespace reference.

`aa_setprocattr_changehat()` parses a hexadecimal token before `^`. If hat names are present, it walks the null-separated name vector supplied by userspace up to the hard limit of 16 entries. It then delegates the actual domain transition to `aa_change_hat()`.

## Dependencies
- AppArmor label rendering, namespace visibility, credential, domain, and procattr helpers.
- Kernel allocation and current-task context.
- The procattr caller is expected to pass a null-terminated buffer.

## Integration Points
- Used by AppArmor LSM procattr hooks for `/proc/<pid>/attr/current`.
- Namespace visibility comes from `policy_ns.c`.
- Hat transitions integrate with domain and task label transition code.

## Risks
- Label visibility must prevent leaking labels from hidden namespaces.
- The change-hat parser accepts multiple null-separated names and must stay within the provided size.
- Invalid token/name combinations return `-EINVAL`; callers depend on precise error behavior.
- A fixed 16-name limit may truncate policy lookup attempts if userspace supplies more names.

## Test/Build Signals
- Build coverage comes through AppArmor procattr support.
- Runtime signals include procattr read strings with profile modes and errors for invalid change-hat input.
- Tests should cover visible versus hidden namespaces, newline output, empty input, token-only restore, multiple hat names, and invalid `<token>^` syntax.
