# Research: sources/gcc/libgo/go/embed/internal/embedtest/testdata/glass.txt

## Purpose
This fixture supplies a short UTF-8 sentence with ordinary punctuation for embed tests. It is a readable golden input that verifies embedding and retrieval without depending on large assets.

## Important APIs/Data Structures
The content is the sentence "I can eat glass and it doesn't hurt me." The important structure is plain text with apostrophe punctuation, suitable for exact string comparisons after embedding.

## Control Flow
There is no internal logic. Tests read the file through embedded variables or `embed.FS` and compare the resulting text to the expected literal.

## Dependencies
It depends only on the surrounding embed test code and the filesystem path remaining stable. There are no compile-time dependencies inside the file.

## Integration Points
The file complements other short-content fixtures like `hello.txt` and `concurrency.txt`, providing variety in text and punctuation. It is also useful for checking that normal UTF-8 text is preserved exactly by embedding.

## Risks
Small punctuation or whitespace edits will break exact-match assertions. Because it reads like a sentence rather than test data, it could be changed casually unless its fixture role is understood.

## Test/Build Signals
Its concise human-readable text and placement in embed testdata are the main signals. The lack of path trickery suggests this fixture is mostly for content preservation, unlike the hidden-directory cases.
