# Research: sources/gcc/move-if-change

**Purpose**

- Replaces a destination file only when the new source content differs, avoiding needless timestamp churn and downstream rebuilds.
- Deletes the temporary/source file when contents are unchanged.

**Important APIs/data structures**

- CLI contract: `SOURCE DEST`.
- Configurable comparator via `CMPPROG`, defaulting to `cmp`.

**Control flow**

- Handles help/version options and validates exactly two non-option arguments.
- If `DEST` exists and `SOURCE` compares equal, removes `SOURCE`.
- Otherwise attempts `mv -f SOURCE DEST`; if that fails, it treats concurrent identical replacement as non-fatal by rechecking the file contents.

**Dependencies**

- Requires shell plus `cmp`, `mv`, and `rm`.
- Frequently used in generated-file workflows where preserving timestamps matters.

**Integration points**

- Common in build systems that first generate into a temp file and then conditionally publish the result.
- Helps GCC and bundled tooling reduce rebuild cascades from unchanged generated artifacts.

**Risks**

- Concurrency handling is opportunistic rather than transactional.
- Assumes bytewise comparison is the right equivalence relation for the generated file.

**Test/build signals**

- Success is silent apart from standard shell errors.
- Correct behavior is inferred when unchanged generated files do not trigger downstream recompilation.
