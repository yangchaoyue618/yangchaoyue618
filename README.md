### What I do

Security tooling and low-level correctness in Go, Rust and TypeScript. I like
bugs where the code and the spec quietly disagree, and fixes you can prove with
a test that fails before the change.

### Featured project

**[fastest-top-10-lines](https://github.com/yangchaoyue618/fastest-top-10-lines)** —
find the ten most frequent lines in a large text, byte-exact, in one pass over
the bytes. No string is built until a line wins. Open-addressed FNV-1a table,
zero allocation in the hot loop, 7 MB in ~210 ms on Node 24.

10 tests cover every documented rule; CI runs them on Node 18-24.

### Writing

Pop-quiz style debugging write-ups from real pull requests:

- [A CSV header with three columns? It throws instead](https://github.com/yangchaoyue618/fastest-top-10-lines) — three reasonable assumptions about CSV that break a ClickHouse client (#3538)
- [One trailing slash and reproducibility is gone](https://github.com/yangchaoyue618/fastest-top-10-lines) — why a prefix map matched nothing in tinygo (#6833)

### Open source

Contributing to security tooling in Go and Rust.

**Fuzz testing** — targets for parsers that read bytes from outside the process, seeded from the fixtures each package's tests already build.

`y509` · `visado` · `opa-authzen-plugin` · `spiffe-compliance-checker`

**Spec conformance** — where a tool's code and the RFC or draft it cites disagree.

`whosent` · `mcp-opa-authz` · `clickhouse-java`

**Coverage** — closing failure branches a table-driven test never reached.

`spiffe-compliance-checker`
