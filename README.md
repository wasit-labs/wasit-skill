# Wasit skill

An agent skill for [Wasit](https://github.com/wasit-labs/wasit), the independent protocol-compliance tester for x402 and MPP on Stellar.

Add it to your AI agent and the agent can test an x402 or MPP service like a real customer: it runs the real payment flow, then checks the chain to see whether the money landed.

## Use it

Give your agent the raw file:

```
https://raw.githubusercontent.com/wasit-labs/wasit-skill/main/SKILL.md
```

It is also listed on [skills.stellar.org](https://skills.stellar.org/).

## What is here

- `SKILL.md`: the skill itself. It describes what Wasit checks, when to use it, and the commands (`npx @wasit-dev/cli test --target <url> --read-only`).

The tool, the checks catalogue and the guides live in the main repository: https://github.com/wasit-labs/wasit . Site: https://usewasit.dev .

## License

Apache License 2.0, as the main repository. See `LICENSE`.
